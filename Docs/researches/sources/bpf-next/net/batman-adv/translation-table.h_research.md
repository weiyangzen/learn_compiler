# Research: sources/bpf-next/net/batman-adv/translation-table.h

Source group: `group-004029-9464dcd0383e`
Grouped report: `Docs/researches/groups/group-004029-9464dcd0383e_research.md`

## `sources/bpf-next/net/batman-adv/translation-table.h`
- Purpose: public TT API and one inline refcount helper.
- Important symbols: init/free, local/global dump, local add/remove, global-origin purge, client lookup (`batadv_transtable_search()`), client ownership/roaming/isolation queries, commit/resize helpers, temporary-entry add, cache init/destroy, and inline `batadv_tt_global_entry_put()`.
- Dependencies/config: exposes TT types through `main.h` and kernel netlink/skbuff types.
- Integration role: shared header for routing, sending, netlink, and mesh-interface code that needs TT services.
- Risks/study notes: exported API spans data-plane, control-plane, and memory-cache lifecycle concerns, so call ordering during init/teardown matters.
