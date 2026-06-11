# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/rs.h

Source group: `group-002818-4c8cb830363c`
Grouped report: `Docs/researches/groups/group-002818-4c8cb830363c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/rs.h`
- Purpose: shared declarations for both rate-scaling implementations, including rate descriptors, state structures, bit-packing helpers, and public entry points.
- Important symbols: `struct rs_rate`, `struct iwl_scale_tbl_info`, and `struct iwl_lq_sta` are the main driver-RS state carriers; `struct iwl_lq_sta_rs_fw` is the smaller FW-offload state block; `enum iwl_table_type`, `enum rs_column`, and the `is_*()` macros define the algorithm’s type system; `RS_DRV_DATA_*` packs reduced-TPC and LQ color into `status_driver_data[0]`.
- Dependencies: includes mac80211 types plus `fw-api.h`, `iwl-config.h`, and `iwl-trans.h`; forward-declares `iwl_mvm_sta`/`iwl_mvm_link_sta` to avoid heavier coupling in the header.
- Integration role: this header is the contract between `rs.c`, `rs-fw.c`, and RX/TX call sites such as `rx.c`; it also exposes the init/status/protection APIs used elsewhere in MVM.
- Risks: many rate/type decisions are macro-driven and assume exact bit layouts from firmware headers; `struct iwl_lq_sta` mixes long-lived persistent state with fast-changing algorithm state, so partial resets must respect the `pers` tail-layout convention used in the C files.
- Study notes: `pers.lock` is the visible synchronization point for driver RS updates; the header makes the split between FW-offload state and driver-managed state explicit.
