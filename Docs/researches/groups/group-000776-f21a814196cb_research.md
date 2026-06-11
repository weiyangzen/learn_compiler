## `sources/bpf-next/arch/mips/include/asm/mipsregs.h`
Purpose: central MIPS register/bitfield header. It defines CP0/CP1 register numbers, status/cause/config bit encodings, TLB/page-table constants, and the inline-asm helpers used to read/write privileged registers and issue TLB/guest-TLB operations.

Important symbols/configuration:
- `CP0_*` / `C0_*` name both assembler and C/uasm views of CP0 registers, including virtualization (`GUESTCTL*`), page-walker (`PW*`), perf, debug, watch, and vendor-specific registers.
- Large families of bit definitions: `ENTRYLO_*`, `ST0_*`, `CAUSE*`, `EXCCODE_*`, `MIPS_CONF*`, `MIPS_GCTL*`, `MIPS_WATCH*`, `MIPS_PERFCTRL*`, `FPU_CSR_*`, etc.
- Config-driven page sizing via `CONFIG_PAGE_SIZE_*` selects `PM_DEFAULT_MASK`/`PM_HUGE_MASK`.
- ISA/toolchain gating is pervasive: `CONFIG_64BIT`, `CONFIG_CPU_MICROMIPS`, `CONFIG_SYS_SUPPORTS_MIPS16`, `TOOLCHAIN_SUPPORTS_XPA`, `TOOLCHAIN_SUPPORTS_VIRT`, `TOOLCHAIN_SUPPORTS_DSP`, `TOOLCHAIN_SUPPORTS_MSA`.

Dependencies:
- Pulls in `linux/types.h`, `asm/hazards.h`, `asm/isa-rev.h`; many helpers assume hazard/barrier macros and CPU feature macros exist elsewhere.
- Uses local IRQ save/restore, CPU feature flags, and kernel thread flags without defining them here.

Integration role:
- This is the architectural ABI surface for low-level MIPS code: MMU code, exception handlers, virtualization, DSP/MSA/FPU state management, perf counters, and device/vendor code all consume these macros.
- The `read_c0_*` / `write_c0_*` / `read_gc0_*` families standardize privileged register access across 32/64-bit and guest/root contexts.
- `__BUILD_SET_C0` / `__BUILD_SET_GC0` generate common bit-twiddling helpers such as `set_c0_status()` and `clear_c0_config5()` used by higher-level code.

Risks:
- Heavy inline assembly with ISA-mode switching and toolchain fallbacks is easy to break across assemblers or CPU revisions.
- 32-bit kernels accessing 64-bit CP0 state rely on split read/write paths with IRQ disabling; correctness depends on hazard ordering.
- Many bitfields overlap by CPU family; misuse on the wrong core can silently program the wrong semantics.

Study notes:
- Read this in layers: register numbering, status/cause/config bitfields, raw access macros, then higher-level helpers (`tlb_*`, guest TLB ops, DSP/MSA helpers).
- The guest CP0 and XPA/virt fallback macros are especially important for understanding how the tree tolerates older toolchains.

## `sources/bpf-next/arch/mips/include/asm/mmiowb.h`
Purpose: MIPS MMIO write barrier definition.

Important symbols/configuration:
- `mmiowb()` is defined as `wmb()`.
- Includes `<asm/barrier.h>` and then `<asm-generic/mmiowb.h>`.

Dependencies:
- Depends on the MIPS write-memory-barrier implementation in `asm/barrier.h`.

Integration role:
- Provides the arch override for drivers or locking paths that require MMIO ordering semantics.

Risks:
- Semantics are only as strong as `wmb()` on this architecture; callers expecting something more device-specific need to verify that assumption elsewhere.

Study notes:
- This file is intentionally tiny; the main question is whether MIPS equates MMIO ordering with the generic write barrier.

## `sources/bpf-next/arch/mips/include/asm/mmu.h`
Purpose: defines `mm_context_t`, the MIPS per-`mm_struct` architectural MMU context payload.

Important symbols/configuration:
- Union of `u64 asid[NR_CPUS]` and `atomic64_t mmid` supports either per-CPU ASIDs or a global MMID scheme.
- `vdso` stores per-mm VDSO mapping state.
- Branch-delay emulation support fields: `bd_emupage_lock`, `bd_emupage_allocmap`, `bd_emupage_queue`.

Dependencies:
- Uses `linux/atomic.h`, `linux/spinlock.h`, `linux/wait.h`; expects `NR_CPUS` and `u64` from broader kernel headers.

Integration role:
- Embedded in `mm_struct->context`; consumed by context-switch and TLB management code in `mmu_context.h` and likely FP branch-delay emulation code.

Risks:
- The ASID/MMID union means code must branch on CPU capability correctly; reading the wrong member would be invalid.
- Emulation-page allocation state is shared mutable state and relies on the lock/waitqueue discipline outside this file.

Study notes:
- This header is mostly data layout; pair it with `mmu_context.h` to see lifetime and mutation rules.

## `sources/bpf-next/arch/mips/include/asm/mmu_context.h`
Purpose: MIPS MMU context lifecycle and switch logic: TLB-miss handler setup, ASID/MMID management, `switch_mm`, and context dropping.

Important symbols/configuration:
- `htw_set_pwbase()` and `TLBMISS_HANDLER_SETUP_*` coordinate software PGD state with hardware page-table walker support.
- `MMID_KERNEL_WIRED` reserves MMID 0 so `ginvt` invalidation does not evict kernel wired entries.
- `asid_version_mask()`, `asid_first_version()`, `cpu_context()`, `set_cpu_context()`, `cpu_asid()` abstract ASID/MMID handling.
- `init_new_context()`, `switch_mm()`, `destroy_context()`, `drop_mmu_context()` are the key lifecycle hooks.

Dependencies:
- Includes scheduler/mm/smp headers plus MIPS barriers, cacheflush, delay-slot emulation, `ginvt`, hazards, and TLB flush support.
- Relies on external symbols/functions such as `cpu_has_htw`, `cpu_has_mmid`, `cpu_data[]`, `get_new_mmu_context()`, `check_switch_mmu_context()`, `ginvt_mmid()`.

Integration role:
- This is the architecture half of `mmu_context` handling for task switches and TLB invalidation.
- It updates per-mm CPU masks, coordinates hardware table walkers, and decides when to invalidate versus reallocate context identifiers.

Risks:
- Context handling is interrupt-sensitive; most paths save/restore local IRQs and assume hazard helpers are correct.
- `drop_mmu_context()` has three distinct behaviors depending on MMID support and activity state; subtle bugs here would manifest as stale translations or over-invalidation.
- Fast-path TLB miss setup differs with `CONFIG_MIPS_PGD_C0_CONTEXT`, so configuration changes affect exception-path state layout.

Study notes:
- The most important control split is `cpu_has_mmid` versus legacy per-CPU ASIDs.
- Follow `switch_mm()` and `drop_mmu_context()` together to understand steady-state and teardown behavior.

## `sources/bpf-next/arch/mips/include/asm/mmzone.h`
Purpose: minimal MIPS NUMA memory-zone glue.

Important symbols/configuration:
- Includes `<mmzone.h>` only under `CONFIG_NUMA`.
- Provides fallback macros `pa_to_nid(addr)` and `nid_to_addrbase(nid)` returning `0` if not defined elsewhere.

Dependencies:
- Depends on `asm/page.h`; optional dependency on generic NUMA mmzone definitions.

Integration role:
- Lets generic memory code compile on both NUMA and non-NUMA MIPS setups without requiring every platform to provide topology helpers.

Risks:
- The default `0` mappings are safe only for non-NUMA/simple setups; platform code must override them where topology matters.

Study notes:
- This is a compatibility shim, not a policy file.

## `sources/bpf-next/arch/mips/include/asm/module.h`
Purpose: MIPS-specific module-loader ABI types and per-module arch state.

Important symbols/configuration:
- `struct mod_arch_specific` tracks DBE exception tables and a `r_mips_hi16_list` relocation chain.
- Defines 64-bit MIPS-specific relocation record layouts `Elf64_Mips_Rel` / `Elf64_Mips_Rela`.
- `CONFIG_32BIT` and `CONFIG_64BIT` select the ELF typedef aliases and relocation extractors `ELF_MIPS_R_SYM()` / `ELF_MIPS_R_TYPE()`.

Dependencies:
- Uses generic ELF types from `<linux/elf.h>`, list primitives, and MIPS exception-table definitions.

Integration role:
- Consumed by the module loader and relocation code to interpret MIPS relocation records and register per-module DBE tables.

Risks:
- ABI layout must exactly match MIPS ELF expectations; mistakes here break module loading at relocation time.
- `struct mips_hi16` is referenced but not defined here, so understanding relocation fixups requires the corresponding loader code.

Study notes:
- The main distinction from generic module headers is MIPS ELF relocation encoding and DBE table support.

## `sources/bpf-next/arch/mips/include/asm/msa.h`
Purpose: interface for MIPS SIMD Architecture state save/restore, register access, enablement, and control-register access.

Important symbols/configuration:
- External state helpers: `_save_msa`, `_restore_msa`, `_init_msa_upper`, plus typed vector register readers/writers `read_msa_wr_*` and `write_msa_wr_*`.
- `read_msa_wr()` / `write_msa_wr()` dispatch on `enum msa_2b_fmt`.
- `enable_msa()`, `disable_msa()`, `is_msa_enabled()` manipulate `MIPS_CONF5_MSAEN` via CP0 config5.
- `thread_msa_context_live()` uses `TIF_MSA_CTX_LIVE`.
- `__BUILD_MSA_CTL_REG` generates accessors for control registers `ir`, `csr`, `access`, `save`, `modify`, `request`, `map`, `unmap`.
- Bitfield definitions for `MSA_IR_*` and `MSA_CSR_*`.

Dependencies:
- Depends directly on `asm/mipsregs.h` and `asm/inst.h`, plus task/thread flag infrastructure.
- Toolchain compatibility is handled by `TOOLCHAIN_SUPPORTS_MSA` with raw-encoding fallbacks for `cfcmsa`/`ctcmsa`.

Integration role:
- Used by context-switch/FPU code and by any kernel code that needs direct access to MSA vector or control registers.

Risks:
- Correctness depends on CPU feature checks and FPU hazard sequencing around config5 toggles.
- The format-dispatch API will `BUG()` on invalid `fmt`; callers must validate inputs.
- Toolchain fallback paths duplicate instruction encodings in macros, which are brittle.

Study notes:
- Separate “state management” (`save_msa`, `restore_msa`) from “register I/O” (`read_msa_wr`, control-register builders).
- The constant-folding checks around `cpu_has_msa` are a deliberate optimization pattern.

## `sources/bpf-next/arch/mips/include/asm/msc01_ic.h`
Purpose: register map and bit encodings for the MIPS System Controller interrupt controller.

Important symbols/configuration:
- Offset macros `MSC01_IC_*_OFS` name reset, enable/disable, raw/masked status, level, vector, timer, and setup registers.
- Field macros define shifts/masks/bits for reset, level, shadow RAM, timer config, and per-input setup.
- Absolute address macros derive from `MSC01_IC_REG_BASE`.
- `msc_irqmap_t` describes board IRQ routing with `im_irq`, `im_type`, `im_lvl`; `MSC01_IRQ_LEVEL` / `MSC01_IRQ_EDGE` classify trigger type.
- Declares `init_msc_irqs()` and `ll_msc_irq()`.

Dependencies:
- Requires `MSC01_IC_REG_BASE` from platform code; this file only composes addresses from it.

Integration role:
- Board/SoC interrupt-init code uses this header to program the controller and describe IRQ routing.

Risks:
- Address macros depend on an external base define; a wrong base silently targets the wrong MMIO region.
- Register programming is board-specific because the IRQ map is external.

Study notes:
- Treat this as a hardware register spec in C-preprocessor form; pair it with the init routine implementation for behavior.

## `sources/bpf-next/arch/mips/include/asm/octeon/crypto.h`
Purpose: Octeon COP2 crypto-engine register access macros for MD5/SHA1/SHA256/SHA512 offload.

Important symbols/configuration:
- `octeon_crypto_enable()` / `octeon_crypto_disable()` manage COP2 access around crypto operations.
- `write_octeon_64bit_hash_dword`, `read_octeon_64bit_hash_dword`, `write_octeon_64bit_block_dword`, and `octeon_*_start` macros emit `dmtc2`/`dmfc2`.
- Separate SHA512 helpers target different COP2 register numbers.

Dependencies:
- Includes `linux/sched.h` and `asm/mipsregs.h`; relies on `struct octeon_cop2_state`, `cpu_to_be64`, and `be64_to_cpu`.

Integration role:
- Provides the low-level primitive layer for Octeon hardware hash implementations in the crypto subsystem.

Risks:
- The file visibly duplicates the SHA1/SHA256/SHA512 helper block verbatim, which is a maintenance smell and could hide accidental divergence later.
- Endianness handling is inconsistent across helpers: MD5 block/hash paths explicitly convert, while SHA1/SHA256/SHA512 start/hash helpers do not. Callers need to know the hardware contract exactly.
- These macros assume direct COP2 instruction availability and correct enable/disable bracketing.

Study notes:
- Focus first on COP2 register indices and endianness treatment; that is the real ABI here.
- The duplication suggests this header may be generated or copied from vendor sources.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-address.h`
Purpose: Octeon address-format definitions for virtual, physical, IO, scratchpad, and DMA window addressing.

Important symbols/configuration:
- Enums classify XKSEG subspaces and add-window decodes: `cvmx_mips_xkseg_space_t`, `cvmx_add_win_dec_t`, `cvmx_add_win_dma_dec_t`.
- `union cvmx_addr_t` overlays many address interpretations: generic VA, XKPHYS, physical memory/IO, scratchpad, DMA window, DID-space.
- Macros such as `CVMX_ADD_SEG`, `CVMX_ADD_IO_SEG`, `CVMX_ADDR_DIDSPACE`, `CVMX_ADDR_DID`, `CVMX_FULL_DID` construct addresses.
- DID constants enumerate many on-chip units (`CVMX_OCT_DID_*`).

Dependencies:
- Pure type/macro header; it depends on standard fixed-width integer types being available via surrounding includes.

Integration role:
- Shared vocabulary for Octeon MMIO and physical-address construction; other Octeon register headers use `CVMX_ADD_IO_SEG()` heavily.

Risks:
- Bitfield layout differs by `__BIG_ENDIAN_BITFIELD`; code inspecting union members must use the correct build endianness.
- Comments note Octeon-I ignores some upper bits; software portability across Octeon families requires care.

Study notes:
- This is foundational for all `cvmx-*defs.h` headers.
- The union is best read as a hardware decode reference, not a normal in-memory data structure.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-agl-defs.h`
Purpose: autogenerated-style register address and bitfield definitions for the Octeon AGL/GMX Ethernet block.

Important symbols/configuration:
- Large `CVMX_AGL_*` macro set maps MMIO register addresses, often parameterized by port `offset`.
- Many `union cvmx_agl_*` types describe register layouts, with generic and chip-specific variants (`cn52xx`, `cn56xx`).
- Fields cover RX/TX config, MAC address CAMs, frame checks, counters, pause handling, interrupts, and PHY/clock/drive settings.

Dependencies:
- Relies on `CVMX_ADD_IO_SEG()` and fixed-width integer types from surrounding Octeon infrastructure.

Integration role:
- Driver and board-support code use these macros/unions to configure and inspect the AGL MAC block without hardcoding numeric offsets.

Risks:
- Very large generated register headers are easy to misuse because many fields are reserved or model-specific.
- Variant sub-structs imply the same register has different valid layouts on different chips; choosing the wrong view will misdecode bits.

Study notes:
- Start with top-level address macros, then only the union types relevant to the driver path you are studying.
- The repeated `*_s`, `*_cn52xx`, `*_cn56xx` pattern is common across Octeon hardware headers.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-asm.h`
Purpose: Octeon assembly helper macros for barriers, cache operations, prefetch hints, popcount, and `rdhwr`.

Important symbols/configuration:
- Defines `CVMX_SYNC`, `CVMX_SYNCW`, `CVMX_SYNCIOBDMA`, `CVMX_SYNCS`, `CVMX_SYNCWS_STR`.
- `__OCTEON__` selects Octeon-specific instructions like `syncw` and `synciobdma`; non-Cavium toolchains fall back to generic `sync`.
- Cache/prefetch helpers: `CVMX_PREPARE_FOR_STORE`, `CVMX_DONT_WRITE_BACK`, `CVMX_CACHE`, plus specific L2 operations.
- `CVMX_ICACHE_INVALIDATE`, `CVMX_DCACHE_INVALIDATE`, `CVMX_POP`, `CVMX_DPOP`, `CVMX_RDHWR`.

Dependencies:
- Includes `octeon-model.h`; also assumes `CVMX_TMP_STR` is defined elsewhere.

Integration role:
- Provides the basic inline-asm building blocks used by Octeon low-level runtime, drivers, and executive-style code.

Risks:
- Barrier semantics differ between Octeon and fallback builds; code depending on `syncw` behavior needs to stay on the intended toolchain/CPU path.
- Several macros are marked deprecated but still present, implying mixed old/new call sites.

Study notes:
- The comment on double `syncw` for CN3XXX errata is the key architectural detail.
- Many higher-level Octeon headers depend on this file’s macro vocabulary.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-asxx-defs.h`
Purpose: register definitions for the Octeon ASX/ASXX interface block, covering per-port enables, timing, loopback, wake-on-LAN, and drive compensation.

Important symbols/configuration:
- `CVMX_ASXX_*` macros compute MMIO addresses by `block_id` and sometimes per-port `offset`.
- Declares `__cvmx_interrupt_asxx_enable(int block)`.
- `union cvmx_asxx_*` types define register layouts, again with chip-specific variants (`cn30xx`, `cn38xx`, `cn50xx`, `cn58xx`).

Dependencies:
- Depends on `CVMX_ADD_IO_SEG()` and standard integer types.

Integration role:
- Used by Octeon network/PHY support to control RX/TX port enables, timing skew, reload/compensation settings, and WOL state.

Risks:
- Address computation mixes block-level and port-level indexing; off-by-one or wrong block selection would program the wrong MAC slice.
- Model-specific union variants matter for field widths such as `prt_en`, `mark`, and compensation controls.

Study notes:
- Compare with `cvmx-agl-defs.h`: `asxx` is more about interface-side tuning and enablement, not full GMX packet accounting.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-boot-vector.h`
Purpose: ABI for Octeon boot-vector/NMI redirection table.

Important symbols/configuration:
- `OCTEON_BOOT_MOVEABLE_MAGIC1` identifies movable boot-bus code.
- `struct cvmx_boot_vector_element` contains `target_ptr` plus three opaque app arguments.
- `cvmx_boot_vector_get()` returns the vector table base.

Dependencies:
- Includes `asm/octeon/octeon.h`.

Integration role:
- Lets software install per-CPU NMI targets; comments document which registers are clobbered by the vectoring code and what state is preserved.

Risks:
- This is an ABI contract with assembly/boot code; structure layout and NMI semantics are fixed.
- `target_ptr` must be a kseg0/xkphys address per the comment.

Study notes:
- The comments are more important than the code here; they define preservation/clobber rules for NMI dispatch.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-bootinfo.h`
Purpose: Octeon bootloader-to-kernel/application ABI describing memory, clocks, board identity, and optional resources.

Important symbols/configuration:
- Versioned by `CVMX_BOOTINFO_MAJ_VER`/`MIN_VER`; current visible layout is major 1, minor 4.
- `struct cvmx_bootinfo` has separate big-/little-endian layouts to preserve the wire ABI.
- Carries stack/heap bounds, DRAM size, free-memory descriptor address, debugger flags, clocks, board type/revision/serial, MAC base/count, optional CF/LED addresses, config flags, FDT address, and extended coremask.
- `CVMX_BOOTINFO_CFG_FLAG_*` enumerate boot/config state.
- Large board/chip enums plus string helpers `cvmx_board_type_to_string()` and `cvmx_chip_type_to_string()`.

Dependencies:
- Includes `cvmx-coremask.h`.

Integration role:
- This is the handoff schema from bootloader to runtime; consumers use it to discover platform identity and boot-time resources.

Risks:
- ABI compatibility is strict; comments explicitly limit allowed structure changes.
- Endianness-specific field order means raw parsing must exactly match CPU mode.
- The string helpers return `NULL` for unknown boards and `"Unsupported Chip"` for unknown chips.

Study notes:
- Treat the struct as a serialized contract, not a normal internal kernel struct.
- The minor-version gated fields show how compatibility is extended over time.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-bootmem.h`
Purpose: boot-time physical memory allocator ABI and API for Octeon.

Important symbols/configuration:
- Defines allocator ABI constants: `CVMX_BOOTMEM_NAME_LEN`, `CVMX_BOOTMEM_NUM_NAMED_BLOCKS`, `CVMX_BOOTMEM_ALIGNMENT_SIZE`, and allocation flags.
- Core metadata structs: `cvmx_bootmem_block_header`, `cvmx_bootmem_named_block_desc`, `cvmx_bootmem_desc`.
- Exposes APIs for init, unnamed/named allocation, range-restricted allocation, once-init allocation, freeing named blocks, raw physical allocation/free, and lock/unlock.

Dependencies:
- Uses fixed-width integer types and assumes bootmem descriptor memory shared with bootloader.

Integration role:
- Boot and early-runtime code use this allocator to reserve physically contiguous memory before normal kernel allocators take over.

Risks:
- ABI comments are explicit: some structures are referenced from bootloader assembly, so layout changes are dangerous.
- `__cvmx_bootmem_phy_free()` warns that wrong size corrupts the free list.
- Alignment and address-range constraints are part of the public contract; misuse yields hard-to-debug early-boot failures.

Study notes:
- Distinguish “descriptor ABI” from “allocator API”.
- Named blocks are the main persistent coordination mechanism between boot stages/components.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-ciu-defs.h`
Purpose: register definitions for the original Octeon CIU interrupt unit.

Important symbols/configuration:
- `CVMX_CIU_ADDR()` composes MMIO addresses from a base, core selector, mask, and stride.
- Address macros cover enable/sum/fuse/NMI/PCI/reset/timer/mailbox/watchdog registers.
- Inline helpers `CVMX_CIU_MBOX_CLRX()`, `CVMX_CIU_MBOX_SETX()`, `CVMX_CIU_PP_POKEX()`, `CVMX_CIU_WDOGX()` switch addresses by Octeon family.
- Union types describe QLM, JTAG, soft reset, timer, and watchdog registers using `__BITFIELD_FIELD`.

Dependencies:
- Includes `asm/bitfield.h`; relies on `cvmx_get_octeon_family()` and family constants from broader Octeon headers.

Integration role:
- Supplies the low-level MMIO map used by interrupt and platform-control code on older Octeon CIU hardware.

Risks:
- Family-dependent inline address selection means support code must know which CIU generation it is on.
- The bitfield helper macro hides endianness/packing details; consumers need compatible definitions.

Study notes:
- This file mixes interrupt control with a few SoC-management registers because CIU owns them on these chips.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-ciu2-defs.h`
Purpose: register-address map for CIU2, the later Octeon interrupt unit.

Important symbols/configuration:
- Pure address macros for ACK, enable, raw/source, summary, and ready registers, mostly parameterized by `block_id` or `offset`.
- Separates IP2/IP3 domains and mailbox/workqueue/watchdog/RML sources.

Dependencies:
- Uses `CVMX_ADD_IO_SEG()` from the Octeon address helpers.

Integration role:
- Gives interrupt-controller code the MMIO constants for CIU2 hardware without embedding register-layout unions.

Risks:
- No typed field descriptions are present here; correctness depends on external code knowing each register’s semantics.
- Block indexing is large (`& 31`), so cross-core routing code must be careful.

Study notes:
- Compared with `cvmx-ciu-defs.h` and `cvmx-ciu3-defs.h`, this one is address-only and much thinner.

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-ciu3-defs.h`
Purpose: register definitions for CIU3, a newer Octeon interrupt controller with programmable destinations and source tables.

Important symbols/configuration:
- Address macros cover fuse/BIST/control, destination tables (`DESTX_*`), interrupt descriptor tables (`IDTX_*`), interrupt source control (`ISCX_*`), timers, NMI, ECC, and ready/slowdown state.
- Rich union set defines layout of CIU3 control, destination, IDT, source-control, ECC, NMI, and timer registers.
- Fields show CIU3’s model: source entries map to IDTs, which target PP or IO destinations with `intsn`/`intidt`.

Dependencies:
- Uses `CVMX_ADD_IO_SEG()` and fixed-width integer types.

Integration role:
- This is the architectural register interface for CIU3 interrupt routing/programming code.

Risks:
- CIU3 is more programmable than earlier CIUs; wrong `IDT`/destination programming can misroute interrupts system-wide.
- ECC status/control registers imply interrupt RAM protection concerns that software must handle explicitly.

Study notes:
- The important conceptual pieces are `ISCX` source state, `IDTX` indirection, and `DESTX` destinations.
- This file is more self-descriptive than CIU2 because it provides typed register views, not just addresses.
