# Research: sources/bpf-next/drivers/net/ethernet/engleder/tsnep_rxnfc.c

Source group: `group-002448-69575bfadf47`
Grouped report: `Docs/researches/groups/group-002448-69575bfadf47_research.md`

## `sources/bpf-next/drivers/net/ethernet/engleder/tsnep_rxnfc.c`
- Purpose: ethtool RX classification support for TSNEP, limited to EtherType-to-queue steering rules backed by hardware assignment registers.
- Important symbols: `tsnep_rxnfc_rule` list management via `tsnep_get_rule()`, `tsnep_add_rule()`, `tsnep_delete_rule()`; rule programming through `tsnep_enable_rule()`/`tsnep_disable_rule()`.
- Dependencies: relies on `adapter->rxnfc_rules`, `adapter->rxnfc_lock`, and TSNEP RX assignment registers/macros from `tsnep.h`.
- Integration role: main driver initializes hardware rule slots with `tsnep_rxnfc_init()`, exposes add/get/delete/all paths through ethtool code elsewhere, and flushes all installed rules during cleanup.
- Risks/study notes: feature scope is intentionally narrow. Only `ETHER_FLOW` with full EtherType mask is accepted; duplicate filters at different locations are rejected. Hardware is programmed before list insertion on add, and disabled before list removal on delete, so ordering is explicit and lock-protected.
