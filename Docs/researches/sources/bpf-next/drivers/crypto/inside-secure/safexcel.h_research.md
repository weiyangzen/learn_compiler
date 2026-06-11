# Research: sources/bpf-next/drivers/crypto/inside-secure/safexcel.h

Source group: `group-001237-d7fd4e9b8c75`
Grouped report: `Docs/researches/groups/group-001237-d7fd4e9b8c75_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/safexcel.h`
Purpose: master header for SafeXcel EIP97/EIP197 support, defining register offsets, firmware constants, packed descriptor/context formats, hardware capability flags, runtime structs, and algorithm externs.  
Important symbols/configuration: register-access macros like `EIP197_HIA_*`, packed descriptors (`safexcel_command_desc`, `safexcel_result_desc`, `result_data_desc`), `struct safexcel_context_record`, runtime structs (`safexcel_ring`, `safexcel_crypto_priv`, `safexcel_context`), and the large extern algorithm inventory.  
Dependencies: Linux crypto APIs, SHA family headers, DMA/driver consumers throughout the SafeXcel implementation.  
Integration role: this is both the hardware ABI definition and the internal software ABI for the SafeXcel driver family.  
Risks/study notes: many packed structs and bitfields are directly hardware-facing and must remain layout-stable; like EIP93, algorithm templates carry mutable per-device pointers in global objects; the breadth of extern declarations shows this header spans a much larger implementation set than the provided `safexcel.c` alone.
