# Research: sources/bpf-next/drivers/net/hyperv/netvsc_bpf.c

Source group: `group-002681-e624b682b26f`
Grouped report: `Docs/researches/groups/group-002681-e624b682b26f_research.md`

## `sources/bpf-next/drivers/net/hyperv/netvsc_bpf.c`
- Purpose: XDP/BPF support for NetVSC, including RX program execution, ndo_bpf program install/remove, VF propagation, and XDP frame transmit.
- Important symbols: `netvsc_run_xdp()`, `netvsc_xdp_fraglen()`, `netvsc_xdp_get()/set()`, `netvsc_vf_setxdp()`, `netvsc_bpf()`, `netvsc_ndoxdp_xmit()`, `netvsc_ndoxdp_xmit_fm()`.
- Dependencies/config: uses XDP/BPF core helpers, VF `ndo_bpf`/`ndo_xdp_xmit` if present, per-channel `bpf_prog` pointers from `struct netvsc_channel`, and `netvsc_xdp_xmit()`/`netvsc_get_hash()` from the rest of the driver.
- Integration role: RX path copies the current RSC packet fragment into a fresh page-backed `xdp_buff`, runs the attached program, and accounts redirect/drop stats. Program install updates all channel pointers and mirrors the program to the associated VF when possible. XDP TX prefers the VF datapath when the VF is active; otherwise it converts frames to skbs and uses the synthetic path.
- Risks/study notes: XDP attach is rejected when `mtu + headers` exceeds one page or when LRO is enabled, so feature interactions are explicit. RX currently copies packet data into a new page before BPF execution instead of running directly on shared buffers, which simplifies ownership but adds cost. VF propagation failure triggers rollback on the synthetic side. Per-channel program refcounting is manual (`bpf_prog_add` plus repeated `bpf_prog_put`), so channel-count assumptions are important when auditing lifetime bugs.
