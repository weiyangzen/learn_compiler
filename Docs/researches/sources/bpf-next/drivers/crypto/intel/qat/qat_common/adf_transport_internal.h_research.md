# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_transport_internal.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_transport_internal.h`
Defines the private transport data model: `adf_etr_ring_data`, `adf_etr_bank_data`, `adf_etr_data`, and debugfs entry structs. It also provides debugfs stubs under `!CONFIG_DEBUG_FS`.

This header is the glue between transport core, debug code, and IRQ handlers. Study notes: `inflights` is a pointer shared between TX and matching RX rings, `head`/`tail` are 16-bit, and lock granularity is split between ring-local and bank-wide spinlocks.
