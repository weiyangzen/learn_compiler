# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/nix.c

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/nix.c`
- Purpose: CN20K mailbox shim for NIX admin-queue enqueue handling.
- Important symbols: `rvu_mbox_handler_nix_cn20k_aq_enq` simply forwards CN20K request/response structs to generic `rvu_nix_aq_enq_inst` via compatible casts.
- Dependencies/integration/risk: depends on `struct.h` for CN20K-specific AQ struct names and on generic AF NIX logic in `rvu.h`. Study note: this file shows CN20K AQ formats are close enough to reuse the generic implementation directly.
