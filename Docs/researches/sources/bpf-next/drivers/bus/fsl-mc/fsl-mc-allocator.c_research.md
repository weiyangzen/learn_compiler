# Research: sources/bpf-next/drivers/bus/fsl-mc/fsl-mc-allocator.c

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bus/fsl-mc/fsl-mc-allocator.c`
- Purpose: resource-pool manager for allocatable fsl-mc objects (`dpbp`, `dpmcp`, `dpcon`) and preallocated MSI-backed IRQ resources.
- Important symbols/config: pool bookkeeping in `struct fsl_mc_resource_pool`; object add/remove helpers; `fsl_mc_resource_allocate/free()` generic pool API; consumer-facing `fsl_mc_object_allocate/free()`; IRQ pool creation via `fsl_mc_populate_irq_pool()` and per-device IRQ allocation via `fsl_mc_allocate_irqs()`.
- Dependencies/integration: tightly coupled to DPRC scanning: allocatable child objects are bound to this allocator driver first so later functional-device probes can request resources; also depends on the MC MSI domain implementation.
- Risks/study notes: resource correctness depends on list membership and `free_count/max_count` invariants; `fsl_mc_object_free()` nulls `consumer_link` but does not visibly remove the device link here, so link lifecycle likely depends on external flags/cleanup elsewhere.
