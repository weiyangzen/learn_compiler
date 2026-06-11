# Research: sources/bpf-next/drivers/of/Kconfig

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/of/Kconfig`
Configuration surface for the OF/device-tree subsystem. It defines the main `OF` menu plus feature toggles for built-in DTBs, flat tree parsing, address/IRQ translation, reserved memory, dynamic tree mutation, overlays, and both boot-time and KUnit tests; several options auto-select parser dependencies like `DTC`, `LIBFDT`, and `CRC32`. Main study note is policy: `OF_UNITTEST` is explicitly unsafe and taints the kernel, while `OF_DYNAMIC`/`OF_OVERLAY` are structured as optional extensions on top of core OF support.
