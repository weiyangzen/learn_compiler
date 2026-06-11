# Research: sources/bpf-next/drivers/s390/crypto/vfio_ap_private.h

Source group: `group-003159-267af2e9bdd0`
Grouped report: `Docs/researches/groups/group-003159-267af2e9bdd0_research.md`

## `sources/bpf-next/drivers/s390/crypto/vfio_ap_private.h`
- Purpose: Shared private types and prototypes for the VFIO AP subsystem.
- Important symbols: `struct ap_matrix_dev` is the global subsystem anchor with host AP config, mdev list, and two main mutexes. `struct ap_matrix` stores adapter/domain/control-domain bitmaps and their maxima. `struct ap_matrix_mdev` packages a VFIO device, requested matrix, guest-visible `shadow_apcb`, KVM hook state, queue hash table, eventfd triggers, and pending host-config additions. `struct vfio_ap_queue` tracks per-APQN mediated ownership, saved AQIC state, reset status, and async reset work.
- Dependencies/configuration: Pulls in KVM, VFIO, mdev, eventfd, hashtable, delay, and AP bus definitions.
- Integration role: Defines the data contract shared between `vfio_ap_drv.c` and `vfio_ap_ops.c`.
- Risks: Many fields are manipulated under external lock discipline rather than internal encapsulation; readers need to know which lock protects which field from the implementation. `saved_isc` uses sentinel `VFIO_AP_ISC_INVALID`.
- Study notes: Understanding the driver is much easier after mapping which structure owns requested config (`matrix`), guest-applied config (`shadow_apcb`), and per-queue interrupt/reset state.
