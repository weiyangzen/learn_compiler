# Research: sources/bpf-next/arch/powerpc/platforms/82xx/km82xx.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/82xx/km82xx.c`
Purpose: Keymile 82xx board support, mainly CPM2 pin mux and clock routing plus standard PQ2 machine wiring. Important symbols: `km82xx_pic_init()`, large `km82xx_pins[]` table, `init_ioports()`, `km82xx_setup_arch()`, and a simple OF platform bus probe initcall. Dependencies are CPM2 pin/clock APIs, OF platform probing, and shared PQ2 restart/IRQ support. Integration role: board init resets CPM2, applies an SIU erratum workaround, then programs pins/clocks for serial, Ethernet, USB, I2C, and SPI lines. Study note: unlike EP8248E there is no extra board-control device; most configuration is direct CPM pinmux state.
