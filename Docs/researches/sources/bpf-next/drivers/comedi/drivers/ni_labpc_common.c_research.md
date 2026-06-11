# Research: sources/bpf-next/drivers/comedi/drivers/ni_labpc_common.c

Source group: `group-001206-9454b852226c`
Grouped report: `Docs/researches/groups/group-001206-9454b852226c_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_labpc_common.c`
Purpose: Shared implementation for Lab-PC ISA, PCI-1200, and DAQCard-1200 drivers, covering AI, AO, 8255 DIO, calibration DACs, EEPROM access, async acquisition, and interrupt handling. This is the functional core of the Lab-PC family in the visible subset.

Important symbols/configuration: `labpc_ai_cmdtest()`, `labpc_ai_cmd()`, and `labpc_interrupt()` implement the async AI state machine; `labpc_ai_scan_mode()` and `labpc_ai_check_chanlist()` encode the board-specific scan-order rules. `labpc_adc_timing()` translates Comedi timing requests onto cascaded 8254 dividers, including the special case where both scan and convert use timers. `labpc_setup_cmd6_reg()` programs Lab-PC-1200-only features like NRSE, unipolar AI/AO, FIFO-half-full interrupts, and scan direction. `labpc_serial_out()/in()`, `labpc_eeprom_*()`, and `write_caldac()` implement serial programming over `CMD5`.

Dependencies/integration: Uses `ni_labpc.h`, `ni_labpc_regs.h`, `ni_labpc_isadma.h`, Comedi 8254/8255 helpers, and the shared IRQ path. `labpc_common_attach()` builds five subdevices: AI, optional AO, 8255 DIO, optional calibration DAC, and optional EEPROM memory.

Risks/study notes: Async AI logic has several hardware-mode branches and tight coupling between command sources, transfer modes, and register bits; this is the highest-risk maintenance area. `labpc_common_detach()` frees `devpriv->counter` with `kfree()` after `comedi_8254_*_alloc()`, so any allocator contract change would matter here. EEPROM writes are limited to user area channels 16-127, a deliberate safety boundary visible in `labpc_eeprom_insn_write()`.
