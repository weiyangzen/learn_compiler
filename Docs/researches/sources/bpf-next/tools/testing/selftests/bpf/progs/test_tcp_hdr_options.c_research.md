# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_tcp_hdr_options.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tcp_hdr_options.c`
- Purpose/integration: sockops-based TCP header-option framework for SYN/SYNACK/FIN/data/nodata cases, including syncookie and fastopen resend logic backed by per-socket storage.
- Key symbols/deps/risks: mutable option globals (`passive_synack_out`, `active_syn_out`, `*_fin_*`, etc.), `hdr_stg_map`, and handlers `handle_hdr_opt_len`, `handle_write_hdr_opt`, `handle_active_estab`, `handle_passive_estab`, `handle_parse_hdr`. Depends heavily on helper APIs `bpf_reserve_hdr_opt`, `bpf_store_hdr_opt`, `bpf_load_hdr_opt`, `bpf_setsockopt`, and macros/types from `test_tcp_hdr_options.h`; the control flow is subtle because callback flags are turned on/off based on syncookie, resend, and fastopen state.
