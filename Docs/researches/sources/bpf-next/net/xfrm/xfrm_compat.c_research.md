# Research: sources/bpf-next/net/xfrm/xfrm_compat.c

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/xfrm_compat.c`
- Purpose: translates XFRM netlink messages and attributes between native 64-bit kernel layout and 32-bit userspace compat layout.
- Important symbols: compat struct definitions mirroring XFRM UAPI with different alignment; `compat_msg_min` and `compat_policy`; translation helpers `xfrm_nlmsg_put_compat`, `xfrm_xlate64`, `xfrm_xlate32`, `xfrm_user_rcv_msg_compat`, `xfrm_alloc_compat`, `xfrm_user_policy_compat`; module registers `xfrm_translator`.
- Dependencies: relies on `xfrm_msg_min`, `xfrma_policy`, netlink parsing/put helpers, and the XFRM translator registration API.
- Integration role: sits on the user ABI boundary so that netlink requests/replies for SAs, policies, AE events, mappings, and IPTFS-related attrs remain usable from compat applications.
- Risks: highly sensitive to structure size/alignment and to enum growth; several `BUILD_BUG_ON` guards and explicit `XFRMA_MAX` checks show maintenance burden when new attrs/messages are added.
- Study notes: `XFRM_MSG_NEWSPDINFO` is a special case with a different attribute type space; this file is best read as two directional translators: kernel->compat reply building and compat->native request expansion.
