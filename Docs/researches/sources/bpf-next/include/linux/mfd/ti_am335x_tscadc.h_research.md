# Research: sources/bpf-next/include/linux/mfd/ti_am335x_tscadc.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/ti_am335x_tscadc.h`
AM335x TSC/ADC MFD core header with register offsets, packed bitfield-builder macros, timing/clock constants, feature descriptors, shared device state, and helper APIs for sequencing control. Important symbols include step configuration/delay field macros, FIFO IRQ bits, `TOTAL_STEPS`, `IDLE_TIMEOUT_MS`, and the combined touchscreen/ADC arbitration fields in `struct ti_tscadc_dev`. Risk is synchronization-heavy: ADC and touchscreen share the sequencer, so `reg_se_cache`, wait queues, and flags are part of the correctness contract.
