# Research: sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_aarch64.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_aarch64.c`
- Purpose: AArch64 register-name/mask backend plus SDT operand normalization.
- Important symbols: `__perf_sdt_arg_parse_op_arm64`, `__perf_reg_mask_arm64`, `__perf_reg_name_arm64`, `__perf_reg_ip_arm64`, `__perf_reg_sp_arm64`.
- Dependencies/integration: regex parsing for SDT operands, `getauxval(HWCAP_SVE)` for optional `VG`, and `sys_perf_event_open` probing to verify extended-register sampling support.
- Risks/study notes: regexes are lazily compiled into static globals; the SVE `VG` bit is only exposed if both HWCAP and perf-event open support align.
