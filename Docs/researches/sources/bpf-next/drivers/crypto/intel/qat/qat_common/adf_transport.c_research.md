# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_transport.c

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_transport.c`
Implements the QAT ring transport layer: ring/bank allocation, DMA-backed ring setup, request enqueue (`adf_send_message`), response draining (`adf_handle_response`), interrupt enable/disable, bank initialization, and global transport lifetime (`adf_init_etr_data`/`adf_cleanup_etr_data`). It depends on hardware CSR ops from `adf_accel_devices.h`, config lookup via `adf_cfg_get_param_value`, ring sizing macros from `adf_transport_access_macros.h`, and debugfs hooks from `adf_transport_internal.h`.

Key symbols and risks: `adf_verify_ring_size`, `ADF_MAX_INFLIGHTS`, `adf_modulo`, `adf_reserve_ring`, `adf_response_handler`, shared `inflights` between TX/RX pairs, and config-driven ring selection. Notable study points are the 0x7F empty signature protocol, threshold-based backpressure (`adf_ring_nearly_full`), TX vs RX ring config split, and a likely cleanup bug: `adf_cleanup_etr_data()` frees `etr_data->banks->rings` after `cleanup_bank()` already freed each bank’s rings, suggesting double-free/invalid free potential.
