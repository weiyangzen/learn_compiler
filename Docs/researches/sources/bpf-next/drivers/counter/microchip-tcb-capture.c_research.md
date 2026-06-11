# Research: sources/bpf-next/drivers/counter/microchip-tcb-capture.c

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/counter/microchip-tcb-capture.c`
Purpose: Microchip/Atmel Timer Counter Block driver covering plain increment mode, quadrature mode, capture registers, compare register, and event generation. Important pieces are `mchp_tc_count_function_*`, action and signal callbacks, capture/compare array extensions, `mchp_tc_watch_validate()`, IRQ handler mapping hardware flags to Counter events, and SoC-specific `atmel_tcb_config` tables. Dependencies include syscon/regmap access to the parent TCB block, clock management per channel, DT `reg` channels, the Microchip UAPI event channel definitions, and Counter chrdev watch support. Integration role: relatively full-featured Counter driver using generic sysfs/chrdev to expose capture/threshold/overflow events. Risks/study notes: quadrature mode requires channels 0 and 1 exactly and only on SoCs with `has_qdec`; IRQ handling assumes channel 0 event registers as the event source, so channel layout is important.
