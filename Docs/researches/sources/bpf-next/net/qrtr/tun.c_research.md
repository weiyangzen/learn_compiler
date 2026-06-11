# Research: sources/bpf-next/net/qrtr/tun.c

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/qrtr/tun.c`
- Purpose: misc-device tunnel exposing a userspace-controlled QRTR endpoint via `/dev/qrtr-tun`.
- Important symbols: `struct qrtr_tun` with SKB queue and waitqueue, `qrtr_tun_send()` for QRTR-to-userspace delivery, and `qrtr_tun_write_iter()` for userspace-to-QRTR injection through `qrtr_endpoint_post()`.
- Dependencies: miscdevice/file operations, SKB queues, iterator-based I/O helpers, and QRTR endpoint APIs.
- Integration role: testing/bridging transport that lets a process act as a QRTR endpoint without kernel transport hardware.
- Risks and study notes: reads return at most current SKB length or caller buffer size with truncation by copy count; writes trust user-provided raw QRTR frames and therefore exercise the full parser in `qrtr_endpoint_post()`.
