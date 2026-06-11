# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_intr.c

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_intr.c`
Purpose: generic interrupt-control resource hookup and programming.
Important symbols/configuration: `vnic_intr_alloc_with_type()` binds interrupt MMIO resources. `vnic_intr_init()` programs coalescing timer/type, mask-on-assertion, and zero credits. `vnic_intr_coalescing_timer_set()` uses `vnic_dev_intr_coal_timer_usec_to_hw()` conversion.
Dependencies/integration: used by ENIC resource initialization after interrupt mode selection and timer clamping.
Risks: relies on prior population of `vdev->intr_coal_timer_info`; wrong conversion factors would misprogram coalescing.
Study notes: simple file; the subtle part is that coalescing timers are specified in microseconds at call sites but written as hardware cycles here.
