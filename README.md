# go-diameter SCTP vs TCP Performance Benchmark

Reproduces [fiorix/go-diameter#175](https://github.com/fiorix/go-diameter/issues/175) — SCTP is orders of magnitude slower than TCP.

## Requirements

- Linux with kernel SCTP support (`sudo modprobe sctp`)
- Go 1.22+

## Run

```bash
go test -bench BenchmarkTransport -benchtime 3s -timeout 120s
```

## Example output

```
BenchmarkTransport_TCP-16      45404       81492 ns/op
BenchmarkTransport_SCTP-16       100   190607597 ns/op
```

SCTP is ~2,340x slower than TCP on localhost.

## Root cause analysis

See [issue comment](https://github.com/fiorix/go-diameter/issues/175).
