# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/ssram_telemetry.h

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/ssram_telemetry.h`
Purpose: Small shared header for SSRAM telemetry discovery state.

Important symbols/configuration:
- `struct pmc_ssram_telemetry { u16 devid; u64 base_addr; }`.
- `pmc_ssram_telemetry_get_pmc_info()` declaration.

Dependencies:
- Used by both `ssram_telemetry.c` and `core.c`.

Integration role:
- Defines the narrow ABI between SSRAM discovery and PMC core initialization.

Risks:
- Minimal; all synchronization and lifetime rules live in the `.c` file, not here.

Study notes:
- This header is intentionally tiny because consumers only need device ID plus PWRM base address.
