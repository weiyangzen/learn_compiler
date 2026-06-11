# Research: sources/bpf-next/include/linux/qed/qed_if.h

Source group: `group-003804-a078b0bd23d5`
Grouped report: `Docs/researches/groups/group-003804-a078b0bd23d5_research.md`

## `sources/bpf-next/include/linux/qed/qed_if.h`
Primary common interface header for the whole `qed` driver family: device/link/DCBX/NVM/pf-parameter structs, interrupt/status-block helpers, debug/logging macros, and the large `qed_common_ops` vtable. Important symbols are `qed_dev_info`, `qed_pf_params` and per-protocol PF param blocks, `qed_sb_info`, `qed_common_ops`, field-manipulation macros (`SET_FIELD`, `GET_FIELD`), and inline status-block helpers `qed_sb_update_sb_idx`/`qed_sb_ack`. Dependencies span kernel PCI/net/devlink APIs and internal headers `common_hsi.h` and `qed_chain.h`. This is the main integration contract for protocol modules; risks are broad API coupling, compile-time feature variation, and concurrency/ordering correctness around interrupts, doorbells, and recovery paths.
