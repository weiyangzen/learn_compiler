# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_debugfs.c

Source group: `group-002413-745d889e93ca`
Grouped report: `Docs/researches/groups/group-002413-745d889e93ca_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_debugfs.c`
- Purpose: exposes a minimal debugfs view of DIM state per RX completion ring.
- Important symbols/configuration: global mount `bnxt_debug_mnt`; `debugfs_dim_read()` renders current `struct dim` fields into text; `debugfs_dim_ring_init()` creates one file per ring under `dim/`; `bnxt_debug_dev_init()` creates a PCI-device directory and populates RX-ring entries; `bnxt_debug_{init,exit}` manage the top-level `bnxt_en` debugfs directory.
- Dependencies: `CONFIG_DEBUG_FS`, debugfs APIs, PCI naming, and the `struct dim` embedded in `bnxt_cp_ring_info`.
- Integration role: read-only observability for adaptive interrupt moderation decisions. It walks `bp->bnapi[]` and only exports rings that actually have RX rings.
- Risks: `debugfs_dim_ring_init()` uses a `static char qname[12]`; debugfs likely copies the name, but the static scratch buffer makes the code non-reentrant-looking. Output is best-effort and can race with DIM state changes because there is no locking around field reads.
- Study notes: useful for understanding how DIM is wired into BNXT: the debugfs code confirms the interesting state lives in `bnxt_cp_ring_info.dim`, not in TX/RX ring structs directly.
