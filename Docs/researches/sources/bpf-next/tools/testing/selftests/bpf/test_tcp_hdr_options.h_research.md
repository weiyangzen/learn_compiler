# Research: sources/bpf-next/tools/testing/selftests/bpf/test_tcp_hdr_options.h

Source group: `group-004604-fe46319b0964`
Grouped report: `Docs/researches/groups/group-004604-fe46319b0964_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_tcp_hdr_options.h`
- Purpose: shared definitions for TCP header option selftests, including option bitfields and, conditionally, BPF-program-side helpers/maps.
- Important symbols/config:
  - `struct bpf_test_option`, `struct hdr_stg`, `struct linum_err`.
  - Option flag bit positions and masks (`OPTION_F_*`, `OPTION_MASK`).
  - TCP option constants and header size limits.
  - Under `BPF_PROG_TEST_TCP_HDR_OPTIONS`: `lport_linum_map`, helper inlines for sockops callback flags, `RET_CG_ERR()` macro that records `__LINE__` and error in a map keyed by `local_port`.
- Dependencies:
  - Base file only needs this header’s types; the conditional section assumes BPF C environment and helper availability.
- Integration role: dual-use header bridging userspace-visible structs and BPF-program-side error/reporting helpers.
- Risks:
  - `__attribute__((packed))` makes layout precise but can create alignment-sensitive accesses.
  - Conditional compilation means the header serves two different compilation contexts; changes must preserve both.
- Study notes:
  - `RET_CG_ERR()` is the key debugging aid: it records exact failing source line into a map for later userspace inspection.
