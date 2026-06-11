# Research: sources/bpf-next/tools/tracing/rtla/src/timerlat.c

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/timerlat.c`
- Purpose: timerlat tool integration layer selecting BPF vs tracefs mode, applying timerlat-specific config, enabling auxiliary analysis/record instances, and dispatching submodes.
- Important symbols/config: `timerlat_apply_config()`, `timerlat_enable()`, `timerlat_analyze()`, `timerlat_free()`, `DEFAULT_TIMERLAT_PERIOD`, `TRACING_MODE_*`, optional `RTLA_NO_BPF`.
- Dependencies/integration: uses osnoise config setters, BPF helpers (`timerlat_bpf_*`), auto-analysis (`timerlat_aa_*`), CPU DMA latency, and optional libcpupower idle-state control.
- Risks/study notes: mode fallback logic is here, but full mode selection details are spread across unseen parse code; BPF action programs are explicitly rejected in tracefs-only mode; root/kernel capability requirements are enforced indirectly through the subsystems it touches.
