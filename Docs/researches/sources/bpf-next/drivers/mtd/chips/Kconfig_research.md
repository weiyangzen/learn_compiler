# Research: sources/bpf-next/drivers/mtd/chips/Kconfig

Source group: `group-002329-5653e71b596f`
Grouped report: `Docs/researches/groups/group-002329-5653e71b596f_research.md`

## `sources/bpf-next/drivers/mtd/chips/Kconfig`
Purpose: Kconfig for low-level RAM/ROM/NOR flash chip drivers, especially CFI/JEDEC probing and geometry options.

Important symbols/configuration: `MTD_CFI` and `MTD_JEDECPROBE` both select `MTD_GEN_PROBE` and `MTD_CFI_UTIL`; `MTD_CFI_ADV_OPTIONS` unlocks byte-swap and geometry pruning; the `choice` among `MTD_CFI_NOSWAP`, `MTD_CFI_BE_BYTE_SWAP`, `MTD_CFI_LE_BYTE_SWAP` controls command/query endianness assumptions; `MTD_CFI_GEOMETRY` enables fine-grained bus-width/interleave symbols (`MTD_MAP_BANK_WIDTH_*`, `MTD_CFI_I*`); `MTD_OTP` enables protection-register support; command-set modules are `MTD_CFI_INTELEXT`, `MTD_CFI_AMDSTD`, `MTD_CFI_STAA`; simple map-backed memories are `MTD_RAM`, `MTD_ROM`, `MTD_ABSENT`; `MTD_XIP` gates execute-in-place-aware behavior.

Dependencies: many symbols depend on `MTD_GEN_PROBE`; some are architecture-limited (`ARCH_IXP4XX`, `HAS_IOMEM`, `ARCH_MTD_XIP`, `!SMP`).

Integration role: determines which chip-command-set drivers and compile-time geometry specializations become available to the MTD core and map drivers.

Risks: geometry pruning can shrink kernel size but may silently exclude actual hardware layouts; byte-swap selection affects probe command correctness; `MTD_OTP` and `MTD_XIP` both opt into behavior with sharp correctness requirements.

Study notes: this file explains why the large CFI command-set drivers contain so many compile-time branches and optional callbacks.
