# Research: sources/bpf-next/arch/x86/kernel/acpi/cstate.c

Source group: `group-000921-b97e6d183cc2`
Grouped report: `Docs/researches/groups/group-000921-b97e6d183cc2_research.md`

## `sources/bpf-next/arch/x86/kernel/acpi/cstate.c`
- Purpose: x86 ACPI C-state support, especially bus-mastering policy for C3-like states and FFH/`MWAIT`-based idle-state probing and entry.
- Important symbols/config: `acpi_processor_power_init_bm_check()`, `acpi_processor_ffh_cstate_probe()`, `acpi_processor_ffh_cstate_enter()`, `acpi_processor_ffh_play_dead()`; per-CPU `cpu_cstate_entry`; `mwait_supported[]`.
- Dependencies: ACPI processor C-state structures, CPUID leaf `CPUID_LEAF_MWAIT`, vendor/family checks, `call_on_cpu()`, `mwait_idle_with_hints()`, `mwait_play_dead()`.
- Integration role: supplies the architecture-specific implementation that lets ACPI processor idle code convert FFH C-state descriptions into actual `MWAIT` hints and entry paths.
- Risks: correctness depends on firmware-provided FFH encodings matching hardware `MWAIT` support; `bm_check`/`bm_control` logic is vendor- and family-specific; per-CPU state must exist before probing and be indexed consistently by `cx->index`.
- Study notes: split the file mentally into two halves: C3 bus-master/cache policy and FFH/`MWAIT` machinery. `reg->access_size & 0x2` on Intel controls whether `bm_sts_skip` is set.
