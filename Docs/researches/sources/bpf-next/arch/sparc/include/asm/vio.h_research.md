# Research: sources/bpf-next/arch/sparc/include/asm/vio.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/asm/vio.h`
Purpose: core SPARC VIO/LDC protocol header for sun4v virtual devices, defining on-wire message formats, ring descriptors, device/driver state, and the public VIO helper API. Important symbols: `vio_msg_tag` and its subtype enums, disk/net descriptor structs, `vio_dring_state`, `vio_dev`, `vio_driver`, `vio_driver_state`, handshake flags (`VIO_HS_*`), version helpers, and driver registration/probe/send prototypes; dependencies are Linux device/core types plus `asm/ldc.h` and `asm/mdesc.h`. Integration/risk/study: this is the ABI contract between VIO drivers and the LDC transport, so layout stability matters; ring helpers assume power-of-two sizing (`vio_dring_avail()` masks with `ring_size - 1`), several structs use flexible arrays, and the inline `void *` arithmetic relies on GNU C semantics.
