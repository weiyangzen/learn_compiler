# Research: sources/bpf-next/tools/include/uapi/linux/if_tun.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/if_tun.h`
Purpose: UAPI for the TUN/TAP character device and its ioctls. Important symbols are the `TUNSET*`/`TUNGET*` ioctls, `IFF_*` mode flags, offload flags (`TUN_F_*`), `struct tun_pi`, and `struct tun_filter`; dependencies are `linux/types.h`, `linux/if_ether.h`, and `linux/filter.h`. Integration role: this header defines both device provisioning/configuration and optional filter/offload control for userspace packet I/O backends. Risks/study notes: some flags are deprecated or have no real effect, TAP-only filtering rules are comment-defined, and `IFF_NO_PI` changes the packet framing ABI.
