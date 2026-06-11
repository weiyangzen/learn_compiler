# Research: sources/bpf-next/include/uapi/linux/vbox_vmmdev_types.h

Source group: `group-003883-1abad3ffbfa3`
Grouped report: `Docs/researches/groups/group-003883-1abad3ffbfa3_research.md`

## `sources/bpf-next/include/uapi/linux/vbox_vmmdev_types.h`
Purpose: shared VirtualBox VMMDev and HGCM type definitions used by guest-host requests and the `vboxguest` ioctl ABI.

- Important symbols: `VMMDEV_ASSERT_SIZE`, `enum vmmdev_request_type`, requestor bitmasks (`VMMDEV_REQUESTOR_*`), HGCM service location structs, HGCM parameter type enums, 32-bit and 64-bit HGCM parameter layouts, `vmmdev_hgcm_pagelist`, and the `VMMDEVREQ_HGCM_CALL` arch-dependent selector.
- Dependencies: `asm/bitsperlong.h`, `linux/types.h`.
- Integration role: defines the cross-arch binary layout for VirtualBox host-guest calls, especially HGCM RPC-style argument passing and page-list descriptions.
- Risks: this file is extremely ABI-sensitive. The compile-time size assertions show that exact struct sizes matter. There are separate 32-bit and 64-bit parameter encodings, and packed unions/pointer fields must match the host protocol exactly.
- Study notes: focus on three layers:
  - request typing and requestor classification;
  - service location descriptor;
  - HGCM parameter marshalling, including pagelist mode for buffer sharing.
