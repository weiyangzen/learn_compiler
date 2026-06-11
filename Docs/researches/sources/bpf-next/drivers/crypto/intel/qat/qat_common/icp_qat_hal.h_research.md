# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hal.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hal.h`
Hardware abstraction definitions for firmware loader and AE control: global CSR offsets, AE-local CSR offsets, FCU CSR offsets, bit positions, address translation macros, and MMIO helper macros over `ADF_CSR_RD/WR`.

Its integration role is low-level bring-up and firmware loading. Study notes: this file is effectively register-map documentation; mistakes here are catastrophic because nearly every macro writes raw MMIO without runtime validation.
