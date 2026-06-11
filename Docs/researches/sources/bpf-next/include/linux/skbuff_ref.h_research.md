# Research: sources/bpf-next/include/linux/skbuff_ref.h

Source group: `group-003812-1e35eff4f3e3`
Grouped report: `Docs/researches/groups/group-003812-1e35eff4f3e3_research.md`

## `sources/bpf-next/include/linux/skbuff_ref.h`
- **Purpose:** Small helper layer for taking and releasing references on skb fragments.
- **Important symbols/configuration:** `__skb_frag_ref()`, `skb_frag_ref()`, `skb_page_unref()`, `__skb_frag_unref()`, `skb_frag_unref()`, and `napi_pp_put_page()`. `CONFIG_PAGE_POOL` changes unref behavior to recycle pages through page-pool when possible.
- **Dependencies:** Directly depends on `skbuff.h`, `netmem` reference helpers, and page-pool recycling.
- **Integration role:** Centralizes fragment refcounting so callers do not open-code `get_netmem()`/`put_netmem()` and page-pool recycling policy.
- **Risks:** `skb_frag_unref()` intentionally skips unref for `skb_zcopy_managed()` skbs, so callers must understand whether ubuf/managed-frag infrastructure owns page references. Incorrect recycle flag use can double-drop or leak.
- **Study notes:** This header is short but semantically important because skb fragment lifetime is now expressed in `netmem_ref`, not just `struct page *`.
