# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/siena_sriov.c

Source group: `group-002648-e15d61ea3732`
Grouped report: `Docs/researches/groups/group-002648-e15d61ea3732_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/siena_sriov.c`
Implements the Siena PF-side SR-IOV backend and the VFDI control channel used by guest VF drivers. Core pieces are `struct siena_vf`, the MCDI SR-IOV/memcpy helpers, VF queue init/fini handlers, PF-managed RX/TX filter programming, peer/status propagation, reset delivery, and event decoding in `efx_siena_sriov_event()`. It depends on buffer-table MMIO programming, filter APIs, MCDI commands, workqueues, and the `vfdi.h` protocol definitions. Risks are high because this is heavily concurrent PF/VF control-plane code; two visible code points deserve scrutiny: `efx_siena_sriov_reset_vf_work()` uses `container_of(work, struct siena_vf, req)` even though the work item was initialized on `reset_work`, and both `efx_vfdi_init_rxq()` / `efx_vfdi_init_txq()` increment queue counts only when `__test_and_set_bit()` reports the bit was already set, which looks inconsistent with first-time queue initialization accounting.
