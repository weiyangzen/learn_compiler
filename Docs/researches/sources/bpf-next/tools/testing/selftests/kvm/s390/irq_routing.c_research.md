# Research: sources/bpf-next/tools/testing/selftests/kvm/s390/irq_routing.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/s390/irq_routing.c`
- Purpose: narrow s390 IRQ-routing validation for adapter-routing offset bounds.
- Key pieces: builds one `KVM_IRQ_ROUTING_S390_ADAPTER` entry, sets `summary_addr`/`ind_addr` to an allocated area, then tests `summary_offset` and `ind_offset` just outside and just inside the allowed page range via `KVM_SET_GSI_ROUTING`.
- Dependencies / risks / notes: requires `KVM_CAP_IRQ_ROUTING`; coverage is intentionally minimal and checks only page-boundary validation with fixed 4-byte end alignment; useful as a UAPI boundary test rather than a full routing-functional test.
