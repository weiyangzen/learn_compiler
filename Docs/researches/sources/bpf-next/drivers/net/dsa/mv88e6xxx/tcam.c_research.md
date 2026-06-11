# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/tcam.c

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/tcam.c`
- **Purpose:** Hardware TCAM entry management: low-level page load/read/flush plus ordered software tracking of installed classifier rules.
- **Key symbols:** `mv88e6xxx_tcam_entry_add/del/find()`, `mv88e6xxx_tcam_insert_entry()` for priority ordering and hardware slot shifting, and family backends `mv88e6390_tcam_entry_add()` / `mv88e6393_tcam_entry_add()`.
- **Dependencies/integration:** Uses `chip->info->tcam_addr`, `chip->info->ops->tcam_ops`, and a `chip->tcam.entries` list; designed to serve `tcflower.c`.
- **Risks:** Entry reordering is destructive and multi-step; failures during move/add can leave software and hardware partially diverged. The 6393 path hardwires TCAM extension block 0/port 0.
- **Study notes:** Separate concerns: software list ordering first, then hardware page programming. Page 0/1 hold match bytes; page 2 holds ingress action fields.
