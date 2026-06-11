# Research: sources/bpf-next/arch/arm/boot/dts/st/Makefile

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/boot/dts/st/Makefile`
Purpose: Kbuild manifest for ST/Nomadik/SPEAr/STM32 ARM DTBs and overlay bundles. It conditionally adds board `.dtb` outputs via `dtb-$(CONFIG_...)` and defines composite `*-dtbs := base.dtb overlay.dtbo` targets used for overlay test/build products.

Important symbols/configuration: `CONFIG_ARCH_NOMADIK`, `CONFIG_ARCH_SPEAR*`, `CONFIG_ARCH_STI`, `CONFIG_ARCH_STM32`, and many `*-dtbs` overlay bundle variables. STM32 entries include both standalone `.dtb`/`.dtbo` files and combined overlay `.dtb` test outputs.

Dependencies/integration: Consumed by the kernel DT build system under `arch/arm/boot/dts`. Overlay bundle variables rely on Kbuild’s DT overlay support and on matching source DTS/DTSO files elsewhere in the tree.

Risks/study notes: Several bundle definitions end with a trailing `\`, so correctness depends on following blank-line handling in make parsing; worth checking against surrounding Kbuild conventions. The STM32 list is dense and easy to desynchronize from actual source filenames or overlay bundle variables.
