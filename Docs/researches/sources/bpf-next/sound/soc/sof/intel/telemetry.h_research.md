# Research: sources/bpf-next/sound/soc/sof/intel/telemetry.h

Source group: `group-004390-f74ee12a8072`
Grouped report: `Docs/researches/groups/group-004390-f74ee12a8072_research.md`

## `sources/bpf-next/sound/soc/sof/intel/telemetry.h`
- Purpose: declares Intel telemetry dump entry point and the packed firmware layout of `struct xtensa_arch_block`.
- Important symbols: `struct xtensa_arch_block` fields for SOC/version/toolchain, PC/exception registers, AR register array, and loop registers; `sof_ipc4_intel_dump_telemetry_state()`.
- Dependencies: includes `ipc4-telemetry.h` for outer telemetry structures and constants like `XTENSA_CORE_AR_REGS_COUNT`.
- Integration role: provides the on-wire sub-structure definition used by `telemetry.c` after mailbox reads.
- Risks: `__packed` layout is ABI-critical; any mismatch with firmware-written data corrupts parsing.
- Study notes: this header exposes the exact register payload expected in the telemetry slot.
