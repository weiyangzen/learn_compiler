# Research: sources/bpf-next/drivers/crypto/amcc/crypto4xx_core.h

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/amcc/crypto4xx_core.h`
Purpose: shared internal header for the PPC4xx driver, defining core device/context objects, ring sizes, per-PD bookkeeping, algorithm wrapper objects, endian-copy helpers, and exported function prototypes. Important symbols: `struct crypto4xx_device` owns descriptor rings and shadow SA/state pools; `struct pd_uinfo` tracks async request metadata and ring usage; `struct crypto4xx_ctx` stores inbound/outbound SA copies plus fallback cipher state; `BUILD_PD_ACCESS` conditionally adds GCC 12 access annotations to `crypto4xx_build_pd()`. Dependencies/integration: all PPC4xx C files include this header; helper functions `crypto4xx_memcpy_{to,from}_le32()` centralize the driver’s endian swizzling. Risks/study notes: a large part of the driver’s correctness depends on matching these software structures to hardware descriptor semantics; the mixed use of normal and `__le32` fields means the endian helpers are part of the ABI, not optional convenience.
