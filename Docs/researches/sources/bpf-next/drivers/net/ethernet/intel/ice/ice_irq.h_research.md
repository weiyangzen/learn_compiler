# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_irq.h

Source group: `group-002500-f03b743402d2`
Grouped report: `Docs/researches/groups/group-002500-f03b743402d2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_irq.h`
- Purpose: data structures and prototypes for IRQ tracking/allocation.
- Important symbols: `struct ice_irq_entry`, `struct ice_irq_tracker`, `struct ice_virt_irq_tracker`, and the public prototypes for PF and VF IRQ allocation helpers.
- Integration role: shared declaration layer for interrupt setup and per-feature vector consumers.
- Risks/study notes: comments clarify that `ice_virt_irq_tracker.base` is the first PF MSI-X vector reserved for VF use, which matters when interpreting PF-relative interrupt registers.
