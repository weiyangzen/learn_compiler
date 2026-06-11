# Research: sources/bpf-next/arch/x86/kernel/cpu/microcode/intel-ucode-defs.h

Source group: `group-000926-ec4cfeef7ae5`
Grouped report: `Docs/researches/groups/group-000926-ec4cfeef7ae5_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/microcode/intel-ucode-defs.h`
Generated/static data table of Intel CPU ID match entries, mapping `(family, model, stepping mask, platform mask)` to `driver_data`. This is data-only but ABI-relevant because it encodes which processor signatures correspond to which internal microcode identifiers. It is consumed elsewhere as an include fragment, not as a standalone translation unit. Risk is maintenance accuracy: a bad mask or driver-data value misroutes microcode selection for specific steppings/platform IDs.
