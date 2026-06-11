# Research: sources/bpf-next/arch/x86/include/asm/thermal.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/thermal.h`
- Thermal vector hook header. Declares init/interrupt helpers when `CONFIG_X86_THERMAL_VECTOR` is enabled, else provides no-op stubs.
- Integration is CPU thermal interrupt support. Risk is mostly config awareness: not all symbols get fallback definitions (`x86_thermal_enabled()` / `intel_thermal_interrupt()` only exist in enabled builds here).
