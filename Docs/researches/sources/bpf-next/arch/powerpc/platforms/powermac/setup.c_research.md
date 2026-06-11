# Research: sources/bpf-next/arch/powerpc/platforms/powermac/setup.c

Source group: `group-000845-33aa4380c44b`
Grouped report: `Docs/researches/groups/group-000845-33aa4380c44b_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/setup.c`
- Purpose: top-level PowerMac machine definition and early boot orchestration: platform probe, feature init, arch setup, CPU info, restart/poweroff paths, OF device instantiation, and console selection.
- Important symbols/config: `pmac_probe()`, `pmac_init()`, `pmac_setup_arch()`, `define_machine(powermac)`, `sys_ctrler`, `pmac_newworld`, and root-device helper `note_bootable_part()`.
- Dependencies: almost every other powermac subsystem here: `pmac_feature_init`, `pmac_nvram_init`, `pmac_pci_init`, `pmac_pic_init`, SMP init, CUDA/PMU/SMU power-control hooks, OF APIs, and debug console helpers.
- Integration role: this is the entry point binding the whole platform into the generic PowerPC machine framework. `pmac_probe()` decides machine compatibility; `define_machine` wires callbacks for IRQ, PCI, time, power, feature calls, and platform-specific post-PCI work.
- Risks: initialization order is critical and explicit. Some early decisions depend on fragile OF properties (`interrupt-controller`, `linux,stdout-path`, `model`, cache nodes). Restart/poweroff fall through to infinite loops if controller-specific backend is unavailable.
- Study notes: read in lifecycle order: `pmac_probe()` -> `pmac_init()` -> `pmac_setup_arch()` -> machine callbacks. The `pmac_show_cpuinfo()` path is a good summary of what the platform thinks it discovered.
