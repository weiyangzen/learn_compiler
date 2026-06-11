# Research: sources/bpf-next/include/net/psp/types.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/psp/types.h`
- Purpose: PSP core type definitions for device config, device/association objects, wire header, skb extension metadata, parsed keys, stats, and driver ops.
- Important symbols: `struct psphdr`, SPI/version/flag macros, `struct psp_dev`, `struct psp_assoc`, `struct psp_skb_ext`, `struct psp_dev_ops`, `struct psp_dev_caps`, `struct psp_dev_stats`.
- Dependencies: mutex/refcount, netdevice, workqueues, netlink extack, `uapi/linux/psp.h`.
- Integration role: defines the kernel-side data model shared by the PSP core and device drivers, including key rotation and association installation/removal.
- Risks/study notes: `struct psphdr` uses optional virtual context words (`vc[]`) but `PSP_HDR_SIZE` hardcodes no optional fields today; generation/key-phase/driver-private-data lifetimes are central to correctness.
