# Research: sources/bpf-next/drivers/misc/genwqe/Kconfig

Source group: `group-002303-2c595d534865`
Grouped report: `Docs/researches/groups/group-002303-2c595d534865_research.md`

## `sources/bpf-next/drivers/misc/genwqe/Kconfig`
- Purpose: build-time configuration for the IBM GenWQE PCIe accelerator driver.
- Important symbols/config: `GENWQE` enables the driver as `tristate`, depends on `PCI && 64BIT`, and selects `CRC_ITU_T`; `GENWQE_PLATFORM_ERROR_RECOVERY` is an integer toggle defaulting to `1` on `PPC64`, `0` elsewhere.
- Dependencies/integration: this file gates compilation of the GenWQE card stack and exposes whether platform-assisted recovery code should be compiled in and default-enabled.
- Risks: `GENWQE_PLATFORM_ERROR_RECOVERY` is an `int` instead of `bool`, so visible code treats it as a general numeric flag; only 64-bit kernels can build the driver.
- Study notes: the help text points userspace ABI readers to `include/linux/genwqe/genwqe_card.h`, which matches the driver’s strong char-device focus.
