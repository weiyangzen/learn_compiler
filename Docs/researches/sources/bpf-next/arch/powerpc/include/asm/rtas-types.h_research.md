# Research: sources/bpf-next/arch/powerpc/include/asm/rtas-types.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/rtas-types.h`
- Pure type/schema header for RTAS argument blocks and RTAS/pSeries error-log wire formats.
- Important structures are `rtas_args`, `rtas_t`, `rtas_error_log`, `rtas_ext_event_log_v6`, `pseries_errorlog`, and `pseries_hp_errorlog`; fields are explicitly big-endian (`__be32`, `__be16`) and sometimes variable-length (`buffer[1]`, `vendor_log[1]`, `data[]`).
- It depends on `linux/compiler_attributes.h` for alignment attributes and is used by `rtas.h` plus firmware/error-log parsing code.
- Risks/study notes: these are ABI-facing packed layouts, so field widths/alignment are critical; `rets` in `rtas_args` points back into `args[]`, which is a subtle convention to remember when tracing call setup.
