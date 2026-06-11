# Research: sources/bpf-next/arch/sh/boards/mach-migor/setup.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-migor/setup.c`
Purpose: full Migo-R board bring-up across Ethernet, keypad, NOR/NAND, LCDC, CEU, SDHI, I2C devices, audio clocking, suspend, and CEU memory reservation. Important symbols/configuration: `migor_nand_flash_cmd_ctl()` and `migor_nand_flash_ready()` implement board NAND wiring, LCDC config switches between WVGA RGB and QVGA SYS16A modes, `migor_devices_setup()` registers self-refresh code, configures BSC/NAND/SDHI/LCDC/CEU pins, slows `video_clk` to 10 MHz for signal quality, and separately initializes CEU coherent memory. Dependencies/integration: SH7722 clock/pinmux, regulator framework, gpiod lookups for camera/video decoder, I2C device registration, and memblock reservation. Risks/study: this file mixes electrical workarounds, media topology, and bus timing; panel choice changes both pinmux and LCDC bus protocol.
