# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_base.h

Source group: `group-002495-9bdf49818032`
Grouped report: `Docs/researches/groups/group-002495-9bdf49818032_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_base.h`
Purpose: public interface for the queue/ring/VSI datapath helpers implemented in `ice_base.c`.

Important symbols/configuration:
- Exported Rx/Tx bring-up APIs: `ice_vsi_cfg_single_rxq`, `ice_vsi_cfg_rxqs`, `ice_vsi_cfg_single_txq`, `ice_vsi_cfg_lan_txqs`, `ice_vsi_cfg_xdp_txqs`.
- Queue allocation/control APIs: `__ice_vsi_get_qs`, `ice_vsi_ctrl_one_rx_ring`, `ice_vsi_wait_one_rx_ring`, `ice_vsi_stop_tx_ring`, `ice_fill_txq_meta`, `ice_qp_ena`, `ice_qp_dis`.
- Interrupt/vector APIs: `ice_vsi_alloc_q_vectors`, `ice_vsi_map_rings_to_vectors`, `ice_vsi_free_q_vectors`, `ice_cfg_itr`, `ice_cfg_txq_interrupt`, `ice_cfg_rxq_interrupt`, `ice_trigger_sw_intr`.
- Timestamp helper: `ice_calc_ts_ring_count`.

Dependencies:
- Includes only `ice.h`; this header is a thin declaration surface over core driver types like `ice_vsi`, `ice_hw`, `ice_tx_ring`, `ice_q_vector`, `ice_txq_meta`.

Integration role:
- Defines the contract other ICE modules use to create, map, program, enable, disable, and tear down queues and interrupt vectors.

Risks:
- The header exposes a broad lifecycle surface without documenting call ordering; correctness depends on callers already knowing the expected sequencing.
- `__ice_vsi_get_qs` remains externally visible despite being an internal-style helper by naming convention.

Study notes:
- Read this header as the minimal index for queue-management entry points; then map each declaration to the concrete sequencing in `ice_base.c`.
