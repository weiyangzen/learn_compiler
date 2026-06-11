# Research: sources/bpf-next/include/acpi/cppc_acpi.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/cppc_acpi.h`
- Purpose: kernel interface for ACPI CPPC (Collaborative Processor Performance Control), exposing CPC register layouts, per-CPU descriptors, performance capability/control structs, and helper APIs used by cpufreq and scheduler-adjacent code.
- Important symbols: CPC versions/counts (`CPPC_V2_REV`, `CPPC_V3_NUM_ENT`), `struct cpc_reg`, `struct cpc_desc`, `enum cppc_regs`, `struct cppc_perf_caps/ctrls/fb_ctrs/cpudata`, and many `cppc_*` / `cpc_*` accessors.
- Dependencies/integration: pulls in ACPI, cpufreq, PCC, and processor headers; PCC completion/error masks show integration with mailbox-backed PCC transports as well as FFH/system-memory register access.
- Risks/study notes: almost every API is config-gated by `CONFIG_ACPI_CPPC_LIB`, with negative-error stubs otherwise. The per-register index ordering is ABI-like within the implementation, so any table parser must populate `cpc_regs[]` exactly as the enum expects; also note bitfield packing/limits around auto activity window encoding.
