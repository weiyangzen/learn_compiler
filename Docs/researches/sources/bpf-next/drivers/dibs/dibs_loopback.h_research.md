# Research: sources/bpf-next/drivers/dibs/dibs_loopback.h

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dibs/dibs_loopback.h`
- Purpose: declares loopback-only structures and init/exit hooks, with stubs when loopback is disabled.
- Key symbols/config: `DIBS_LO_DMBS_HASH_BITS`, `DIBS_LO_MAX_DMBS`, `struct dibs_lo_dmb_node`, `struct dibs_lo_dev`.
- Dependencies/integration: includes `linux/dibs.h`, hashtable, waitqueue, and bitmap support; `#if IS_ENABLED(CONFIG_DIBS_LO)` keeps callers buildable regardless of config.
- Risks/study notes: the header encodes core scaling limits for the loopback device (`5000` DMBs, 12-bit hash); these limits drive allocation sizes and slot bitmap width in the `.c` file.
