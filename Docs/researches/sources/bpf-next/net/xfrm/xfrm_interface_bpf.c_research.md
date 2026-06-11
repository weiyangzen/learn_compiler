# Research: sources/bpf-next/net/xfrm/xfrm_interface_bpf.c

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/xfrm_interface_bpf.c`
- Purpose: exposes unstable TC-BPF kfuncs for reading and setting XFRM metadata on `skb`s used by XFRM interfaces.
- Important symbols: local `struct bpf_xfrm_info { u32 if_id; int link; }`; kfuncs `bpf_skb_get_xfrm_info` and `bpf_skb_set_xfrm_info`; BTF registration set `xfrm_interface_kfunc_set`; init hook `register_xfrm_interface_bpf`.
- Dependencies: requires BTF kfunc registration, `metadata_dst`, `xfrm_md_info`, and the global per-CPU `xfrm_bpf_md_dst`.
- Integration role: lets TC classifier programs attach XFRM routing metadata or read it back, complementing the virtual interface’s collect-metadata mode.
- Risks: explicitly marked unstable ABI; `bpf_skb_set_xfrm_info` refuses to overwrite existing metadata dst and lazily allocates global per-CPU metadata storage, so misuse can fail with `-EINVAL`/`-ENOMEM`.
- Study notes: the `dst_orig` preservation in `set` matters because later XFRM interface transmit code can restore the original routing destination.
