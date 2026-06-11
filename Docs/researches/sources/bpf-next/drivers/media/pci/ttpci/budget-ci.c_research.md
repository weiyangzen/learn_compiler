# Research: sources/bpf-next/drivers/media/pci/ttpci/budget-ci.c

Source group: `group-002175-9199877a5cba`
Grouped report: `Docs/researches/groups/group-002175-9199877a5cba_research.md`

## `sources/bpf-next/drivers/media/pci/ttpci/budget-ci.c`
- Purpose: driver for SAA7146-based “budget” DVB cards with Common Interface, plus MSP430-based IR on supported boards.
- Important symbols/config:
  - Module params `rc5_device` and `ir_debug` affect IR filtering/debug.
  - `struct budget_ci_ir` reconstructs RC5 device/command bytes from MSP430 DEBI reads; `msp430_ir_interrupt()` converts them into rc-core events.
  - CI transport uses fixed DEBI address windows (`DEBIADDR_CICONTROL`, `DEBIADDR_IO`, `DEBIADDR_ATTR`) and control bits like `CICONTROL_RESET`, `CICONTROL_ENABLETS`, `CICONTROL_CAMDETECT`.
  - `ciintf_init()` probes CI firmware version, decides whether IRQ-driven CAM change is supported, registers `dvb_ca_en50221`, and arms GPIO IRQs when possible.
  - `frontend_init()` attaches the proper frontend/tuner/LNB stack by subsystem ID, including DVB-S, DVB-C, DVB-T, and DVB-S2 variants.
- Dependencies/integration:
  - Uses `budget.h`, rc-core, `dvb_ca_en50221`, and a large frontend/tuner set (`stv0299`, `stv0297`, `tda1004x`, `stb0899`, `stb6100`, `lnbp21`, `tda827x`, etc.).
  - Shares SAA7146 IRQ space across TS, IR, and CI CAM notifications.
- Risks:
  - IR byte reconstruction explicitly acknowledges lost/reordered bytes; non-`full_rc5` mode emits incomplete scancodes.
  - CI behavior depends on firmware version (`0xa2` has no CAM IRQ support), so polling and IRQ paths both exist.
  - Frontend attach/reset code is board-specific and timing-sensitive, especially the STB0899 reset sequence.
- Study notes:
  - `budget_ci_irq()` is the central fan-out: IR on `MASK_06`, transport on `MASK_10`, CAM IRQ on `MASK_03`.
  - CI slot state is tracked as a small software state machine (`NONE`, `PRESENT`, `RESET`, `READY`) shared by polling and IRQ callbacks.
