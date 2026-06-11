# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-firmware.c

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-firmware.c`
- Purpose: initializes chip clocks/DDR, loads CPU and APU firmware images, starts the embedded processors, and provides firmware halt/power helpers.
- Important symbols/config: firmware files `v4l-cx23418-cpu.fw` and `v4l-cx23418-apu.fw`; many clock/PLL/DDR register definitions; `struct cx18_apu_rom_seghdr` describes segmented APU firmware format with `"mgeS"`/`"rdeH"` sync markers.
- Key flows: `load_cpu_fw_direct()` and `load_apu_fw_direct()` copy firmware into paged device memory with readback verification; `cx18_init_power()` programs PLLs and clock trees; `cx18_init_memory()` applies board DDR timings; `cx18_firmware_init()` resets processors, loads firmware, reinitializes the SCB, starts CPU/APU, validates responsiveness with `CX18_CPU_DEBUG_PEEK32`, and finalizes GPIO-related register state.
- Dependencies/integration: tightly coupled to `cx18-io.h`, SCB/mailbox/IRQ setup, and board DDR config from card tables; used during first open and teardown.
- Risks/study notes: almost all register programming uses hardware-specific magic values justified only by comments; firmware loading relies on page-window switching via `cx18_setup_page()` and readback verification, so addressing bugs are catastrophic; timing sleeps are part of the protocol.
