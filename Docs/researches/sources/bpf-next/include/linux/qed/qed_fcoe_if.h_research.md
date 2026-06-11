# Research: sources/bpf-next/include/linux/qed/qed_fcoe_if.h

Source group: `group-003804-a078b0bd23d5`
Grouped report: `Docs/researches/groups/group-003804-a078b0bd23d5_research.md`

## `sources/bpf-next/include/linux/qed/qed_fcoe_if.h`
FCoE-facing interface header exposing stats, device info, offload parameters, TID block storage, callback ops, and the `qed_fcoe_ops` dispatch table. Important pieces are `qed_fcoe_params_offload`, `qed_fcoe_tid`, `qed_fcoe_stats`, and lifecycle methods like `start`, `acquire_conn`, `offload_conn`, and `destroy_conn`. Dependencies are `qed_if.h` plus FCoE types such as `fc_addr_nw` coming from the FCoE common headers shown earlier. Integration role is the narrow API layer used by an FCoE client driver to drive firmware/storage offload; main risks are opaque handle/fw_cid lifetime management and keeping the offload parameter struct aligned with the underlying ramrod HSI.
