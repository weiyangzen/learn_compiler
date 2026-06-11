# Research: sources/bpf-next/tools/testing/selftests/net/hsr/hsr_common.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/hsr/hsr_common.sh`
Purpose: Shared shell helpers for HSR/PRP tests, mostly around ping execution, IPv6 gating, and failure handling.

Important symbols/configuration: `is_v6` detects `:` in an address. `do_ping` runs a short 2-packet ping and marks global `ret` on failure. `do_ping_long` runs 10 pings and validates exactly `10 transmitted 10 received 0% loss`, explicitly rejecting duplicates. `stop_if_error` exits early if the shared `ret` was set. `check_prerequisites` only checks availability of `ip`.

Dependencies: `../lib.sh`, `ip`, `ping`, optional IPv6 support controlled by the caller’s `ipv6` boolean.

Integration role: Centralizes repetitive validation for HSR/PRP scripts so they can focus on topology setup.

Risks: `do_ping_long` parses localized ping output by forcing `LANG=C`, but still relies on exact wording and field positions. IPv6 tests silently no-op when the caller’s `ipv6` flag is false.

Study notes: The shared `ret` global is the main control channel across these scripts.
