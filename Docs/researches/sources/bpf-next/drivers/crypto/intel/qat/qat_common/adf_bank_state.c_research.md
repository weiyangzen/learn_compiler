# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_bank_state.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_bank_state.c`
Bank CSR snapshot/restore logic for ring-pair migration/reset support. `adf_bank_state_save()` serializes status/interrupt/ring registers through `adf_hw_csr_ops`, while `adf_bank_state_restore()` replays base/config/head/tail state carefully to preserve full/empty semantics and revalidates restored status registers. Dependencies are the CSR-ops abstraction, ETR BAR access, and the `adf_bank_state` layout. Integration role: reusable state preservation across reset/migration on devices that wire `bank_state_save/restore`. Risks/study notes: restoration is deliberately conservative when exception state was present; TX/RX head/tail ordering is subtle and tied to `tx_rx_gap`.
