# Research: sources/bpf-next/include/linux/if_tun.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/if_tun.h`
- Purpose: kernel-private TUN/TAP device helpers, especially for socket lookup and XDP frame tagging.
- Important symbols: `tun_get_socket()`, `tun_get_tx_ring()`, `TUN_XDP_FLAG`, `tun_is_xdp_frame()`, `tun_xdp_to_ptr()`, `tun_ptr_to_xdp()`, `tun_ptr_free()`, and `struct tun_msg_ctl`.
- Dependencies/integration: depends on UAPI TUN and virtio-net, plus optional `CONFIG_TUN` support and `ptr_ring`.
- Risks: XDP tagging stores metadata in pointer low bits, so only aligned pointers are safe and callers must round-trip through the helpers.
- Study notes: the dual transport of ordinary pointers vs XDP-tagged pointers is the key implementation detail here.
