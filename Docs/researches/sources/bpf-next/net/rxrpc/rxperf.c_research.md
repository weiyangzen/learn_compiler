# Research: sources/bpf-next/net/rxrpc/rxperf.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/rxperf.c`
- Purpose: an in-kernel AF_RXRPC test server. It opens a listening kernel socket on service 147/port 7009, precharges accepts, unmarshals a tiny perf protocol (`send`/`recv`/`rpc`), drains request data, sends zero-page replies plus a fixed magic-cookie trailer, and provisions a security keyring with RxKAD and optional RxGK server keys.
- Integration/risk/study: depends on kernel RxRPC server APIs, workqueues, keyrings, and crypto enctype discovery. It is explicitly test-only: fixed secrets, simple unmarshalling, and manual work/call lifecycle management are acceptable here but are not a model for production service code.
