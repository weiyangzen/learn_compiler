# Research: sources/bpf-next/drivers/input/serio/hp_sdc_mlc.c

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/hp_sdc_mlc.c`
Purpose: glue layer binding the generic HIL MLC core to the HP SDC transport.  
Important symbols/configuration: global `hp_sdc_mlc` instance and private `hp_sdc_mlc_priv`; transport callbacks `hp_sdc_mlc_in()`, `hp_sdc_mlc_out()`, `hp_sdc_mlc_cts()`; ISR `hp_sdc_mlc_isr()` converts SDC HIL status/data pairs into `mlc->ipacket[]`.  
Dependencies/integration: depends directly on both `hil_mlc.c` exports and `hp_sdc.c` transaction/IRQ-hook APIs; `hp_sdc_mlc_init()` registers the MLC then claims the raw HIL IRQ hook.  
Risks/study notes: packet reconstruction is subtle because address bits are split across 5x status and HILDATA bytes; semaphore ownership (`isem`, `osem`, `csem`) is transport-visible and easy to deadlock if callback behavior changes; `emtestmode` provides a local echo/test path that alters normal hardware assumptions.
