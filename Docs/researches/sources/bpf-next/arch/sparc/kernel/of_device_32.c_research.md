# Research: sources/bpf-next/arch/sparc/kernel/of_device_32.c

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/of_device_32.c`
Purpose: 32-bit SPARC OF-to-platform-device enumerator with custom address translation for PCI, SBUS, and AMBA/AMBAPP buses. Important pieces are the `of_busses[]` translator table, `build_device_resources()`, `scan_one_device()`, and `scan_tree()/scan_of_devices()`. Dependencies include OF properties (`reg`, `assigned-addresses`, `ranges`, `intr`, `interrupts`), `sparc_config.build_device_irq()`, platform-device registration, and shared helpers from `of_device_common.*`. Integration role: boot-time population of platform devices and translated resources/IRQs for non-pci OF nodes on sparc32/LEON. Risks/study notes: resource translation walks parent buses manually and falls back to 1:1 mapping in several hierarchy cases; architecture-specific IRQ decoding prefers legacy `intr` when present.
