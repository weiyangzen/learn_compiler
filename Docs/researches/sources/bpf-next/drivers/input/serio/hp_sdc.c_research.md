# Research: sources/bpf-next/drivers/input/serio/hp_sdc.c

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/hp_sdc.c`
Purpose: low-level HP System Device Controller driver implementing queued transactions, IRQ demux, and shared access to timer/HIL/cooked interrupt streams.  
Important symbols/configuration: singleton `hp_sdc`; exported IRQ hook registration/release APIs and transaction queue APIs; core engine is `hp_sdc_put()` plus `hp_sdc_tasklet()`; ISR routes by `HP_SDC_STATUS_IRQMASK`; `no_hpsdc` module param disables the driver.  
Dependencies/integration: serves as the hardware backend for `hp_sdc_mlc.c`; uses architecture-specific MMIO/IO accessors (`gsc_*`, `in_8/out_8`), platform bus probing, and delayed auto-load of `"hp_sdc_mlc"` on hppa.  
Risks/study notes: complex lock interplay (`lock`, `ibf_lock`, `rtq_lock`, `hook_lock`) and mixed IRQ/tasklet contexts make queue state easy to misuse; timeouts convert reads into synthetic completion with `HP_SDC_ACT_DEAD`; transaction bytecode in `seq[]` is ABI-like and worth tracing carefully.
