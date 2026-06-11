# Research: sources/bpf-next/arch/mips/kernel/head.S

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/head.S`
Purpose: primary MIPS kernel entry assembly for boot CPU and SMP secondary startup.

Key symbols/configuration: `kernel_entry`, `setup_c0_status_*` macros, optional raw boot entry `__kernel_entry`, BSS clearing, firmware arg saving (`fw_arg0`-`fw_arg3`), initial stack/thread setup, relocatable-kernel handoff, and `smp_bootstrap`.

Dependencies/integration: consumes `kernel-entry-init.h` hooks, CP0 status setup, linker symbols like `__bss_start`, `init_thread_union`, and transitions to `start_kernel` or `start_secondary`.

Risks/study notes: this code runs before normal C environment setup, so ordering is essential. `CONFIG_RELOCATABLE` changes the control flow significantly by copying/relocating the kernel before jumping via `jr.hb`.
