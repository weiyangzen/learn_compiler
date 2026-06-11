# Research: sources/bpf-next/net/wireless/Makefile

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/wireless/Makefile`
- Purpose: build graph for cfg80211 and wireless extension objects.
- Important symbols/config: `obj-$(CONFIG_CFG80211) += cfg80211.o`, `cfg80211-y` object list, optional `debugfs.o`, WEXT compatibility objects, and generated sources `shipped-certs.c` / `extra-certs.c`.
- Dependencies: generated cert sources consume `net/wireless/certs/*.hex` or external `.x509` files via `CONFIG_CFG80211_EXTRA_REGDB_KEYDIR`; `CFLAGS_trace.o := -I$(src)` gives trace compilation access to local headers.
- Integration role: assembles the monolithic `cfg80211.o` from many translation units and wires optional regdb certificate embedding into the final object.
- Risks: generation rules are shell-heavy; malformed external key dirs or empty command substitution are guarded but still build-fragile. Generated cert blobs directly affect regulatory signature trust roots.
- Study notes: `clean-files` confirms these generated `.c` files are build artifacts, not source-controlled logic.
