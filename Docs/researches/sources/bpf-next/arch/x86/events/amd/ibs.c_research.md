# Research: sources/bpf-next/arch/x86/events/amd/ibs.c

Source group: `group-000907-9eb5afb9dc6d`
Grouped report: `Docs/researches/groups/group-000907-9eb5afb9dc6d_research.md`

## `sources/bpf-next/arch/x86/events/amd/ibs.c`
- Purpose: implements AMD IBS perf PMUs (`ibs_fetch`, `ibs_op`), their event lifecycle, NMI sample handling, MSR programming, sysfs format/capability exposure, and APIC/EILVT setup needed to receive IBS NMIs.
- Important symbols:
  - `struct perf_ibs`: per-PMU descriptor with MSRs, masks, capability-dependent behavior, per-CPU active event pointer, and `get_count()` callback.
  - `enum ibs_states` plus `struct cpu_perf_ibs`: explicit state machine for `ENABLED/STARTED/STOPPING/STOPPED` to survive late NMIs after disabling hardware.
  - `perf_ibs_init()`: validates event type/config, derives sample period from `attr` vs raw `config`, enforces exclusivity, and populates `hw.extra_reg` for extended filters.
  - `perf_ibs_handle_irq()`: reads IBS MSRs, updates counts, reconstructs precise RIP/data-source metadata, applies kernel/user filtering, emits raw + memory samples, and rearms the PMU.
  - `amd_ibs_init()`: global bring-up path; probes CPUID capabilities, validates/assigns IBS APIC vectoring, installs CPU hotplug hooks, then registers PMUs/NMI handler.
- Configuration/interface:
  - `attr.config` encodes raw IBS control bits; `config1`/`config2` add software-only filters and threshold knobs (`ldlat`, `fetchlat`, `strmst`).
  - Dynamic sysfs `format`/`caps` groups are exposed only when matching `ibs_caps` bits are present.
  - `forward_event_to_ibs()` translates precise core PMU events like `cpu-cycles:p` into IBS op events.
- Dependencies/integration:
  - Strongly tied to x86 perf core (`perf_pmu_register`, overflow accounting, callchain/raw sample helpers), APIC/NMI plumbing, AMD IBS MSR definitions from `asm/amd/ibs.h`, and CPU feature flags/errata gates.
  - Uses CPU hotplug and syscore suspend/resume hooks so APIC routing and disable sequencing survive CPU online/offline and power transitions.
- Risks/quirks:
  - Stop/start ordering is deliberately subtle; comments document races with late NMIs and WARN paths if ordering changes.
  - Several CPU-family errata are encoded in behavior (`fetch_count_reset_broken`, zero-RIP ignore, erratum 1293 handling, family 10h disable sequence).
  - `perf_ibs_check_period()` rejects low nibble bits while `perf_ibs_init()` silently masks them for explicit sample periods; callers may observe inconsistent validation.
  - Filtering physical/raw address exposure depends on privilege flags and explicit post-read scrubbing.
- Study notes:
  - Follow the control flow `perf_ibs_init()` -> `perf_ibs_add/start()` -> `perf_ibs_handle_irq()` -> `perf_ibs_stop/del()`.
  - The memory sample decoding helpers (`perf_ibs_get_mem_lvl`, `perf_ibs_get_mem_snoop`, `perf_ibs_parse_ld_st_data`) are the core ABI-facing logic for `PERF_SAMPLE_DATA_SRC/WEIGHT/ADDR`.
