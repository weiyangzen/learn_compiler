# Research: sources/bpf-next/net/xfrm/xfrm_state_bpf.c

Source group: `group-004160-bfe880b87d41`
Grouped report: `Docs/researches/groups/group-004160-bfe880b87d41_research.md`

## `sources/bpf-next/net/xfrm/xfrm_state_bpf.c`
- Purpose: exposes unstable BPF kfuncs for XDP programs to look up and release `struct xfrm_state`.
- Important symbols: `struct bpf_xfrm_state_opts` defines the ABI-like options block; `bpf_xdp_get_xfrm_state()` performs validated lookup; `bpf_xdp_xfrm_state_release()` drops the acquired ref; `register_xfrm_state_bpf()` registers the kfunc set for `BPF_PROG_TYPE_XDP`.
- Dependencies/configuration: depends on BTF/kfunc registration, XDP context layout (`xdp_md`/`xdp_buff`), network-namespace lookup by ID, and `xfrm_state_lookup()` from the SAD code.
- Integration role: narrow observability/control hook from XDP BPF into XFRM state objects. The verifier-enforced acquire/release contract maps directly onto XFRM refcounting.
- Risks: interface is explicitly unstable, so callers cannot rely on long-term compatibility. `opts__sz` must exactly match `BPF_XFRM_STATE_OPTS_SZ`; netns lookup must pair `get_net_ns_by_id()` with `put_net()`. Only lookup errors are surfaced through `opts->error`.
- Study notes: this is not a general BPF XFRM API, just a low-level XDP-only state lookup/release pair.
