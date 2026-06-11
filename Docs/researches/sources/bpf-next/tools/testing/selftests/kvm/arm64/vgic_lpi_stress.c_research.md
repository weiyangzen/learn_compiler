# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/vgic_lpi_stress.c

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/vgic_lpi_stress.c`
Purpose: stress test for KVM ITS/LPI delivery under concurrent MSI signaling and vCPU handling. Important symbols: global `test_data`, ITS setup helpers (`guest_setup_its_mappings()`, `guest_invalidate_all_rdists()`, `guest_setup_gic()`), memslot layout setup, `signal_lpi()`, worker threads, and throughput reporting. Dependencies/integration: uses `gic_v3_its.h`, `vgic.h`, ITS command queue tables in guest memory, `KVM_SIGNAL_MSI`, and a vgic-v3 + ITS-enabled VM. Risks/study notes: correctness depends on careful guest memory placement and shared guest/host struct sync; vCPUs spin instead of `WFI` so stop signaling is observable; the stress result is a throughput metric, not per-LPI accounting validation.
