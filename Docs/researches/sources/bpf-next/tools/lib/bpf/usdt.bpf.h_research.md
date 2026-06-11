# Research: sources/bpf-next/tools/lib/bpf/usdt.bpf.h

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/bpf/usdt.bpf.h`
- Purpose: BPF-side runtime support for libbpf USDT attachments, including map definitions, argument decoding helpers, and convenience macros for typed handlers.
- Important symbols: `struct __bpf_usdt_arg_spec`, `struct __bpf_usdt_spec`, weak maps `__bpf_usdt_specs` and `__bpf_usdt_ip_to_spec_id`, helpers `bpf_usdt_arg_cnt()`, `bpf_usdt_arg_size()`, `bpf_usdt_arg()`, `bpf_usdt_cookie()`, macro `BPF_USDT(...)`.
- Configuration: `BPF_USDT_MAX_SPEC_CNT`, `BPF_USDT_MAX_IP_CNT`, and fixed `BPF_USDT_MAX_ARG_CNT` must stay in sync with user-space parser.
- Dependencies: BPF helpers (`bpf_map_lookup_elem`, `bpf_probe_read_kernel`, `bpf_probe_read_user`, `bpf_get_attach_cookie`), `pt_regs` layout, `bpf_tracing.h` macro machinery, and `LINUX_HAS_BPF_COOKIE` kconfig extern.
- Integration role: consumes spec IDs provisioned by user-space `usdt.c`; at runtime resolves current probe spec via cookie or IP map and decodes arguments into normalized `long` values.
- Risks/study notes: header explicitly marks API/layout unstable; big-endian handling is special-cased; struct layout compatibility with user-space copies is critical; weak maps mean user objects must actually include this header for libbpf USDT support to work.
