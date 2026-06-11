## `sources/bpf-next/arch/riscv/include/asm/alternative.h`
Provides the C-side interface for RISC-V alternatives patching when `CONFIG_RISCV_ALTERNATIVE` is enabled: boot/module/early-boot application entry points, `struct alt_entry`, and vendor/cpufeature patch callbacks. Key integration points are `alternative-macros.h`, `hwcap.h`, and `patch_id` packing helpers; main risk is that `old_offset`/`alt_offset` are relative encodings, so offset fixing and stage ordering must stay consistent across loaders, modules, and early boot.

## `sources/bpf-next/arch/riscv/include/asm/arch_hweight.h`
Implements arch popcount helpers with runtime dispatch to ZBB `cpop/cpopw` instructions, falling back to software hweight helpers when ISA/toolchain support is absent. Important symbols are `CPOPW`, `__arch_hweight{8,16,32,64}`, and `riscv_has_extension_likely(RISCV_ISA_EXT_ZBB)`; the study point is that support is gated both by Kconfig/toolchain and runtime feature detection.

## `sources/bpf-next/arch/riscv/include/asm/archrandom.h`
Defines RISC-V arch random-seed support around the `CSR_SEED` interface, with `csr_seed_long()` repeatedly harvesting 16-bit entropy chunks and `arch_get_random_seed_longs()` exposing one machine word of entropy when Zkr exists. Dependencies are `csr.h` and `processor.h`; risks are retry exhaustion, `SEED_OPST_DEAD` fatal state, and the fact that plain `arch_get_random_longs()` is stubbed to return 0.

## `sources/bpf-next/arch/riscv/include/asm/asm-extable.h`
Defines assembly and inline-asm macros for emitting `__ex_table` entries with RISC-V-specific `type` and packed `data` fields, including uaccess and unaligned-load fixups. Integration depends on `gpr-num.h` register-number macros and MMU presence; the notable ABI detail is the 4-byte alignment plus relative `.long` offsets followed by 16-bit `type` and `data`.

## `sources/bpf-next/arch/riscv/include/asm/asm-offsets.h`
Thin bridge to generated offset constants via `generated/asm-offsets.h`. Its role is purely integration for assembly sources, so any mismatch is a build-generation issue rather than logic here.

## `sources/bpf-next/arch/riscv/include/asm/asm-prototypes.h`
Collects assembly-visible C prototypes for trap handlers, fork return paths, vector helpers, and some compiler runtime helpers (`__ashlti3` etc.). It depends on `ftrace.h` and generic asm prototypes; study notes are the `CONFIG_RISCV_ISA_V`/`CONFIG_MMU` gating and the centrality of these declarations to entry/exit assembly linkage.

## `sources/bpf-next/arch/riscv/include/asm/asm.h`
Core RISC-V assembly utility header defining width-dependent mnemonics (`REG_L`, `REG_S`, `RISCV_PTR`, `SZREG`), per-CPU address macros, GP loading, register save/restore blocks, and kprobe blacklist emission. Integration is architecture-wide; risks are xlen/pointer-size assumptions and heavy dependence on generated offsets like `PT_*` and `TASK_TI_CPU_NUM`.

## `sources/bpf-next/arch/riscv/include/asm/assembler.h`
Assembly-only helper layer for suspend context restore, a simple page copy loop, VDSO landing-pad emission, and ELF GNU property note emission for control-flow related features. It depends on `asm.h`, `asm-offsets.h`, and `csr.h`; study focus should be the low-level state-restore CSR/register ordering and the conditional VDSO property notes for ZICFILP/ZICFISS.

## `sources/bpf-next/arch/riscv/include/asm/atomic.h`
Implements RISC-V atomic and atomic64 primitives using AMOs for simple ops and LR/SC loops for conditional ones like `fetch_add_unless`, with ordered/relaxed variants encoded through AQ/RL bits and fences. Dependencies are `cmpxchg.h` and generic atomic64 fallback rules; the main risk surface is memory-order correctness and the separate 32-bit vs 64-bit code generation paths.

## `sources/bpf-next/arch/riscv/include/asm/barrier.h`
Defines architectural memory barriers, acquire/release load-store helpers, and `smp_mb__after_spinlock()` semantics, with optional ZAWRS-backed `smp_cond_load_relaxed()`. It builds on `cmpxchg.h` and `fence.h`; study notes are the explicit distinction between device+memory barriers and memory-only SMP barriers.

## `sources/bpf-next/arch/riscv/include/asm/bitops.h`
Supplies bit-scan and atomic bit operations, optionally accelerated by ZBB for `ffs/fls/__ffs/__fls`, and AMO-based set/clear/change bit primitives with ordered lock/unlock variants. Dependencies include `barrier.h`, `bitsperlong.h`, `arch_hweight.h`, and alternatives/hwcap; major risks are ordering assumptions on non-lock variants and correct AQ/RL usage on lock helpers.

## `sources/bpf-next/arch/riscv/include/asm/bug.h`
Defines BUG/WARN trap encoding around `ebreak`, bug-table entry layout, and helpers like `GET_INSN_LENGTH()` for compressed vs 32-bit instruction decoding. Integration points are generic bug infrastructure and `asm.h`; the ABI-relevant detail is that bug table entries may store relative or absolute pointers depending on `CONFIG_GENERIC_BUG_RELATIVE_POINTERS`.

## `sources/bpf-next/arch/riscv/include/asm/bugs.h`
Declares the RISC-V mitigation state enum and the public API for the T-Head ghostwrite mitigation flow. It is a small integration header; the main study point is the ordered semantic of `UNAFFECTED`, `MITIGATED`, then `VULNERABLE`.

## `sources/bpf-next/arch/riscv/include/asm/cache.h`
Defines cacheline constants and alignment contracts for DMA and slab allocation on specific configs. Integration is broad but simple; the main risk is that architecture allocation alignment changes under `CONFIG_RISCV_DMA_NONCOHERENT` and non-MMU flat loader assumptions.

## `sources/bpf-next/arch/riscv/include/asm/cacheflush.h`
Provides icache flush helpers (`fence.i` locally or SMP hooks), dcache cleanliness tracking via `PG_arch_1`, vmalloc cache/TLB coordination, and noncoherent DMA cache-alignment hooks. Dependencies include MM/page types and generic cacheflush; study notes are that icache range flushes degrade to whole-cache flushes and 64-bit vmalloc invalidation uses the `new_vmalloc` per-CPU bitmap array.

## `sources/bpf-next/arch/riscv/include/asm/cacheinfo.h`
Declares a small cacheinfo ops extension (`get_priv_group`) plus query helpers for cache size and geometry. Its integration role is userspace-facing cache AUXV population and platform-specific cache attribute exposure.

## `sources/bpf-next/arch/riscv/include/asm/cfi.h`
Exposes RISC-V handling for Clang CFI failures and defines `__bpfcall` when `CONFIG_CFI` is enabled. The important point is the fallback stub returning `BUG_TRAP_TYPE_NONE`, so consumers can compile unconditionally.

## `sources/bpf-next/arch/riscv/include/asm/checksum.h`
Implements `ip_fast_csum()` and declares `do_csum()` plus 64-bit `csum_ipv6_magic()`, with optional ZBB-accelerated folding logic. Dependencies are `asm-generic/checksum.h`, uaccess, and runtime extension detection; risk centers on separate 32-bit carry-folding behavior versus 64-bit rotate/fold sequences.

## `sources/bpf-next/arch/riscv/include/asm/clint.h`
Declares the CLINT `mtime` MMIO pointer for M-mode builds, explicitly documenting assumptions beyond the ISA about layout and ordering. Its role is a low-overhead clocksource/timex integration point; the main study note is that this is a direct cross-subsystem dependency on the CLINT driver.

## `sources/bpf-next/arch/riscv/include/asm/clocksource.h`
Just re-exports `asm/vdso/clocksource.h` as the arch clocksource interface. It is an integration shim with no logic.

## `sources/bpf-next/arch/riscv/include/asm/cmpxchg.h`
Large core header implementing `xchg`, `cmpxchg`, 128-bit cmpxchg (with ZACAS on RV64), and `__cmpwait` using ZAWRS, with optimized ZABHA/ZACAS byte/halfword fast paths and LR/SC fallbacks otherwise. Dependencies are extensive (`alternative-macros.h`, `fence.h`, `hwcap.h`, `insn-def.h`, `cpufeature-macros.h`, `processor.h`, `errata_list.h`); study focus should be size-dispatched code paths, fence placement for acquire/release/full ordering, and masked subword emulation via 32-bit aligned LR/SC loops.

## `sources/bpf-next/arch/riscv/include/asm/compat.h`
Defines compat-task detection, `compat_user_regs_struct`, and conversion helpers between compat register layout and native `pt_regs`. Integration depends on thread flags (`TIF_32BIT`) and generic compat types; the ABI risk is that this struct and field ordering directly model user-visible 32-bit register state.

## `sources/bpf-next/arch/riscv/include/asm/cpu.h`
Empty placeholder required by ACPI core includes. Its role is compatibility rather than functionality.

## `sources/bpf-next/arch/riscv/include/asm/cpu_ops.h`
Declares the architecture CPU hotplug/boot callback interface `struct cpu_operations`, current ops pointers, and `cpu_set_ops()`. Integration is SMP boot/hotplug; study notes are that `cpu_stop` must not fail and is only compiled with `CONFIG_HOTPLUG_CPU`.

## `sources/bpf-next/arch/riscv/include/asm/cpu_ops_sbi.h`
Provides SBI-specific CPU operations declarations and `struct sbi_hart_boot_data` carrying hart-local `tp` and `sp` boot pointers. It is the SBI backend contract for the generic `cpu_operations` layer.

## `sources/bpf-next/arch/riscv/include/asm/cpufeature-macros.h`
Defines fast inline runtime ISA-extension predicates, optionally patched by the alternatives framework via `asm goto` sequences. Dependencies are `hwcap.h` and `alternative-macros.h`; the key study note is the dual-mode behavior: alternatives-based branch patching when enabled, otherwise bitmap lookup via `__riscv_isa_extension_available()`.

## `sources/bpf-next/arch/riscv/include/asm/cpufeature.h`
Central ISA/cpu-feature description header: per-CPU vendor/arch/imp IDs, per-hart ISA bitmaps, extension metadata descriptors, unaligned-access probing state, static keys, and ELF hwcap export. Integration spans procfs/cpuinfo, user ISA exposure, misalignment policy, and feature validation; risks are mostly around keeping extension IDs, subset/superset relationships, and runtime fallback behavior coherent.

## `sources/bpf-next/arch/riscv/include/asm/cpuidle.h`
Defines `cpu_do_idle()` as `mb()` plus `wait_for_interrupt()`. The explicit barrier is the main integration detail: idle entry must complete prior IO/MEM accesses before WFI.

## `sources/bpf-next/arch/riscv/include/asm/crash_reserve.h`
Sets crashkernel reservation alignment and low/high address limits using `PMD_SIZE`, `dma32_phys_limit`, and `memblock_end_of_DRAM()`. It is purely kdump reservation policy glue.

## `sources/bpf-next/arch/riscv/include/asm/csr.h`
The foundational CSR/status/interrupt/exception constant header plus inline CSR accessors (`csr_read`, `csr_write`, `csr_swap`, set/clear variants). It defines many ABI-visible bitfields and numbers for status, SATP/HGATP, AIA, vector, seed entropy, and mode-dependent aliases (`CSR_STATUS`, `RV_IRQ_*`); any consumer of traps, MMU, timers, virtualization, or feature detection depends on this staying exact.

## `sources/bpf-next/arch/riscv/include/asm/current.h`
Binds `current` to register `tp` and exposes `current_stack_pointer` from `sp`. The critical assumption is that `thread_info` sits at offset 0 of `task_struct`, making this header tightly coupled to context-switch and task layout rules.

## `sources/bpf-next/arch/riscv/include/asm/delay.h`
Declares the architecture timebase and busy-wait interfaces `udelay`, `ndelay`, and `__delay`. It is a pure declaration header whose correctness depends on matching low-level timer implementation elsewhere.

## `sources/bpf-next/arch/riscv/include/asm/dma-noncoherent.h`
Declares pluggable non-standard cache-maintenance ops for noncoherent DMA and the registration function. Integration is platform-specific DMA; the risk is that missing or incorrect cache op registration breaks coherency guarantees outside standard CMO support.

## `sources/bpf-next/arch/riscv/include/asm/dmi.h`
Maps generic DMI early/runtime remap/allocation helpers onto `memremap`, `memunmap`, and `kzalloc`. It is straightforward platform plumbing for firmware tables.

## `sources/bpf-next/arch/riscv/include/asm/efi.h`
Defines RISC-V EFI hooks for init, page mappings, IRQ flag masking, kernel-image alignment, virtual-call setup/teardown, and icache synchronization. Dependencies span MMU, TLB, page table, IO, and CSR headers; study points are the strict kernel image alignment rule and that initrd placement is unrestricted in system RAM.

## `sources/bpf-next/arch/riscv/include/asm/elf.h`
Collects ELF ABI policy for RISC-V: machine/class checks, hwcap export, ET_DYN base, AUXV cache descriptors, compat personality changes, and VDSO additional pages support. Integration touches exec, cacheinfo, cpufeature, compat, and core dumping; risks are user ABI visible because these macros shape loader behavior, auxiliary vectors, and core register layout.

## `sources/bpf-next/arch/riscv/include/asm/entry-common.h`
Defines a user-exit preparation hook that restores deferred vector state, plus declarations for page fault, breakpoint, misaligned access, and user CFI handlers. Integration is exception return flow; the notable risk is the special-case vector restore with IRQs already disabled and no separate vstate flag bookkeeping.

## `sources/bpf-next/arch/riscv/include/asm/errata_list.h`
Holds vendor errata alternative patch macros, including trap handler replacement, sfence.vma workarounds, pause opcode substitution, SVPBMT/T-Head MAE page-type synthesis, and cache block op alternatives. Dependencies include CSR, instruction encodings, hwcap, vendor IDs, and vendor extension headers; study notes are that this is the main bridge from feature/errata IDs to patched inline assembly behavior.

## `sources/bpf-next/arch/riscv/include/asm/errata_list_vendors.h`
Enumerates per-vendor erratum IDs and counts behind config gates. Its main role is keeping patch IDs stable within each vendor namespace.

## `sources/bpf-next/arch/riscv/include/asm/exec.h`
Declares `arch_align_stack()`. It is a minimal exec ABI hook with no local logic.

## `sources/bpf-next/arch/riscv/include/asm/extable.h`
Defines the in-memory exception table entry layout and helper rules for relative extables, plus prototypes for general fixup and BPF-specific handlers. Integration is trap fixup and BPF JIT exception recovery; the ABI-relevant point is the struct layout `int,int,short,short`.

## `sources/bpf-next/arch/riscv/include/asm/fence.h`
Provides fence string/macro helpers and SMP-only acquire/release/full barrier expansions used by atomics and MMIO code. It is tiny but central to ordering semantics across the arch headers.

## `sources/bpf-next/arch/riscv/include/asm/fixmap.h`
Defines the RISC-V fixed virtual address slots, especially FDT mappings, text poke slots, earlycon, and early_ioremap bootmaps, with `__set_fixmap()` interface. Integration is early boot and paging setup; the important study note is the PMD/PGD alignment constraint around the FDT fixmap region.

## `sources/bpf-next/arch/riscv/include/asm/fpu.h`
Declares kernel FPU availability and critical-section helpers `kernel_fpu_begin/end()`. It is a narrow wrapper over switch/context support and `has_fpu()`.

## `sources/bpf-next/arch/riscv/include/asm/ftrace.h`
Defines ftrace ABI and patching details for RISC-V, including the `auipc`+`jalr` call pair model, nop sizes, compat syscall filtering, and the arch-specific register snapshot layout for `CONFIG_DYNAMIC_FTRACE_WITH_ARGS`. This header is ABI/tooling-heavy: patch encodings, register save layout, and helper accessors must match assembly trampolines exactly.

## `sources/bpf-next/arch/riscv/include/asm/futex.h`
Implements futex atomic ops and cmpxchg on user addresses using AMOs/LRSC wrapped with exception-table based fault recovery. Dependencies are `uaccess.h`, `asm-extable.h`, and optional user access enable/disable hooks; the main risk is user-fault handling correctness around inline asm labels and extable fixups.

## `sources/bpf-next/arch/riscv/include/asm/gdb_xml.h`
Contains static XML feature descriptions and protocol strings used by the KGDB/GDB stub for 32-bit or 64-bit RISC-V CPUs. This is debugger ABI material: register names, order, and bit sizes must match `kgdb.h` offsets and actual trap-frame conventions.

## `sources/bpf-next/arch/riscv/include/asm/gpr-num.h`
Defines assembly and inline-asm mappings from architectural register names to numeric IDs. Its role is support infrastructure for instruction encoders and extable register packing.

## `sources/bpf-next/arch/riscv/include/asm/hugetlb.h`
Provides RISC-V hugepage hooks, especially dcache cleanliness clearing and a set of SVNAPOT-specific huge PTE operations when that ISA extension is enabled. Integration is MM/hugetlb and page table manipulation; the conditional API surface is a key study point.

## `sources/bpf-next/arch/riscv/include/asm/hwcap.h`
Defines the internal logical numbering for single-letter and multi-letter ISA extensions and aliases such as `RISCV_ISA_EXT_SxAIA`. This numbering is a core dependency for ISA bitmaps, cpufeature detection, hwprobe, and alternatives patch IDs, so stability matters.

## `sources/bpf-next/arch/riscv/include/asm/hwprobe.h`
Adds helpers for validating hwprobe keys, identifying bitmask-style keys, comparing probe pairs, and MMU-gated async probe lifecycle hooks. Integration is with the userspace hwprobe syscall ABI; the risk is key/value semantics changing without synchronized userspace expectations.

## `sources/bpf-next/arch/riscv/include/asm/image.h`
Defines the RISC-V kernel image header format, magic values, endianness flags, version fields, and the C struct layout. This is binary/boot ABI: loader-visible field order, sizes, and little-endian assumptions must remain exact.

## `sources/bpf-next/arch/riscv/include/asm/insn-def.h`
Provides low-level instruction construction macros/macros-as-strings for RV instructions and special ops like HFENCE, CBO, PREFETCH, and pause/WRS encodings. It underpins inline asm and assembly sources that need exact encodings; risks are opcode field mistakes and config-dependent `.insn` vs `.4byte` emission differences.

## `sources/bpf-next/arch/riscv/include/asm/insn.h`
Defines instruction masks, extractors, match predicates, immediate decode/encode helpers, and compressed-instruction decoding utilities. Integration spans probes, kprobes, trap emulation, and ftrace/jump analysis; this is tooling/decoder-critical code where bitfield mistakes directly break control-flow inspection and instruction emulation.

## `sources/bpf-next/arch/riscv/include/asm/io.h`
Builds ordered MMIO block/string accessors (`reads*`, `writes*`, `ins*`, `outs*`) and PCI I/O port emulation on top of `mmio.h`, with explicit fences for ordering against memory and timers. Dependencies include `mmiowb.h`, early ioremap, and MMU PCI IO base definitions; study notes are the careful before/after fence pairs and the distinction between memory-mapped and port-style IO semantics.

## `sources/bpf-next/arch/riscv/include/asm/irq.h`
Declares arch IRQ helpers for SMP backtraces, interrupt-controller fwnode plumbing, hart index mapping, and ACPI-specific irqchip/GSI translation APIs. Integration crosses firmware description and interrupt-controller setup; the config-gated ACPI stubs make absence explicit.

## `sources/bpf-next/arch/riscv/include/asm/irq_stack.h`
Defines per-CPU IRQ stack pointers, `call_on_irq_stack()`, and VMAP-stack allocation alignment rules. The main integration concern is keeping VMAP stack alignment consistent so overflow detection works.

## `sources/bpf-next/arch/riscv/include/asm/irq_work.h`
Reports whether irq_work has a dedicated interrupt source by checking `CONFIG_SMP`. It is a tiny policy hook for generic irq_work.

## `sources/bpf-next/arch/riscv/include/asm/irqflags.h`
Implements local interrupt enable/disable/save/restore directly via `CSR_STATUS` and `SR_IE`. This is central low-level IRQ state handling; the main study point is that restore only sets `SR_IE` based on saved flags rather than rewriting all status bits.

## `sources/bpf-next/arch/riscv/include/asm/jump_label.h`
Defines static-branch inline assembly and jump table entry layout for RISC-V, with both nop- and jump-based forms. This is patching/tooling-sensitive infrastructure: emitted alignment, `.option norvc`, relative table entries, and key-address encoding must match runtime jump-label patching logic.

## `sources/bpf-next/arch/riscv/include/asm/kasan.h`
Defines KASAN shadow layout formulas for the RISC-V virtual address space and declares init hooks under `CONFIG_KASAN`. The core study note is how `KASAN_SHADOW_START/END/OFFSET` derive from `VA_BITS`, module space, and page-directory alignment.

## `sources/bpf-next/arch/riscv/include/asm/kdebug.h`
Defines a tiny `die_val` enum for trap/oops reporting, although the include guard name still says ARC. The mismatch is a small maintenance smell but not a functional issue in this header alone.

## `sources/bpf-next/arch/riscv/include/asm/kexec.h`
Defines kexec/kdump memory limits, crash register save setup, arch-specific `kimage_arch`, relocation blob symbols, and file-loader hooks. This is binary handoff infrastructure; ABI-relevant parts are the relocation entry points and the expectation that `struct pt_regs` snapshots are accurate during crash transitions.

## `sources/bpf-next/arch/riscv/include/asm/kfence.h`
Implements minimal KFENCE pool init and page protection by toggling `_PAGE_PRESENT` in the kernel PTE then flushing the local TLB range. Integration depends on page table helpers and preemption control; the risk is that PTE mutation plus TLB flush must stay synchronized for fault behavior correctness.

## `sources/bpf-next/arch/riscv/include/asm/kgdb.h`
Defines the RISC-V KGDB register ABI: register count, offsets, breakpoint size, buffer sizing, register names, and exposed stub feature string. It is tightly coupled to debugger tooling and `gdb_xml.h`; adding registers requires bumping `DBG_MAX_REG_NUM` and keeping XML/offset tables consistent.

## `sources/bpf-next/arch/riscv/include/asm/kprobes.h`
Declares kprobe support state for RISC-V, including per-CPU control blocks, breakpoint/single-step handlers, and instruction-slot sizing. Integration depends on `asm/probes.h`; the key study note is `MAX_INSN_SIZE == 2`, reflecting support for up to two halfwords of relocated instruction material.

## `sources/bpf-next/arch/riscv/include/asm/kvm_aia.h`
Defines KVM’s guest Advanced Interrupt Architecture state for VMs and VCPUs, static availability key, CSR save areas, device ops, and a large API surface for IMSIC/APLIC injection, save/restore, attr handling, and CSR emulation. This header is the interrupt-virtualization contract; risks are high because structure fields like IMSIC addresses, hart indices, and CSR snapshots are consumed across KVM, irqchip, and SBI paths.

## `sources/bpf-next/arch/riscv/include/asm/kvm_gstage.h`
Declares guest-stage MMU state (`struct kvm_gstage`), mapping descriptions, GPA geometry helpers, and APIs for mapping/splitting/unmapping/write-protecting guest memory. Dependencies are KVM types and HGATP geometry from `csr.h`; study notes are the xlen-dependent index width and the translation from `pgd_levels` to guest-stage mode (`SV32X4/SV39X4/...`).

## `sources/bpf-next/arch/riscv/include/asm/kvm_host.h`
Main KVM arch header defining per-VM and per-VCPU state, exit statistics, guest/host CPU context layouts, interrupt bitmaps, MMIO/CSR decode state, SBI/AIA/PMU/timer/fwft contexts, and request IDs. This is the central ABI between generic KVM core and RISC-V backend; field layout and semantics matter widely for context switch code, register ioctl handling, and guest exit/re-entry behavior.

## `sources/bpf-next/arch/riscv/include/asm/kvm_isa.h`
Declares helpers for mapping KVM ISA extension numbers to base ISA bits, checking host support, and validating enable/disable permissions. It is a small policy/API header for virtual ISA configuration.

## `sources/bpf-next/arch/riscv/include/asm/kvm_mmu.h`
Declares KVM MMU operations for ioremap/iounmap, page mapping, PGD allocation/free, and HGATP update. It is an interface layer over guest-stage page table management.

## `sources/bpf-next/arch/riscv/include/asm/kvm_nacl.h`
Defines KVM’s NACL/SBI shared-memory interface, availability static keys, per-CPU shmem state, helper macros for scratch/CSR access, and hfence command encoding. This is a low-level virtualization transport contract with significant binary/endianness sensitivity; study focus should be shmem layout offsets, dirty-bitmap CSR writes, and the many static-branch mediated fallbacks to native CSR ops.

## `sources/bpf-next/arch/riscv/include/asm/kvm_tlb.h`
Declares KVM hypervisor fence request types, queued hfence record layout, and local/remote TLB and fence-i processing APIs. Integration is between MMU updates and VCPU request processing; the main risk is keeping `order`, `addr`, `size`, `asid`, and `vmid` semantics coherent across queueing and execution.

## `sources/bpf-next/arch/riscv/include/asm/kvm_types.h`
Defines `KVM_ARCH_NR_OBJS_PER_MEMORY_CACHE` as 32. This is a small sizing knob for KVM MMU cache behavior.

## `sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_config.h`
Defines the once-initialized guest virtualization configuration block (`henvcfg`, `hstateen0`, `hedeleg`, `hideleg`) and lifecycle hooks to populate/load it. It is policy/state glue for VCPU capability exposure.

## `sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_fp.h`
Declares guest/host floating-point state save/restore/reset APIs and per-register ioctl accessors, with no-op stubs when `CONFIG_FPU` is disabled. Integration is with `kvm_cpu_context` and ISA bitmaps; risk comes from matching real F/D support to save/restore paths.

## `sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_insn.h`
Defines KVM instruction-emulation decode structs for MMIO and CSR operations, an enum of emulation return codes, and helpers for WFI, CSR return, virtual instruction handling, and MMIO load/store/return. This is the core interface between trap decode and userspace exits.

## `sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_pmu.h`
Defines KVM virtual PMU structures and APIs when `CONFIG_RISCV_PMU_SBI` is enabled, including firmware/hardware counter bookkeeping, snapshot buffers, CSR read handlers, and SBI-facing PMU operations. This is both ABI- and state-heavy: counter indices, bitmap sizes, CSR exposure, and snapshot GPA fields directly shape guest PMU behavior.

## `sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_sbi.h`
Defines KVM’s SBI emulation framework: extension status enum, return struct, extension descriptor with handlers/init/reset/state-reg hooks, and declarations for all supported SBI extensions. Integration spans guest ecall handling, reset, register ioctls, PMU/fwft/vendor extensions, and userspace exits; the key study point is that handlers return Linux error codes while the wrapper translates to SBI semantics.

## `sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_sbi_fwft.h`
Declares per-feature FWFT configuration records and the per-VCPU FWFT context, with extra 64-bit flags for supported pointer-masking lengths. It is a small state container for the SBI firmware-features extension.

## `sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_timer.h`
Defines KVM guest timer calibration state and per-VCPU timer state, including hrtimer fallback, sstc enablement, and runtime-selected next-event backend. Integration is guest time virtualization and timer CSR handling; the important risk is consistency between `next_cycles`, `next_set`, and whichever backend (`stimecmp` or hrtimer) is active.

## `sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_vector.h`
Declares KVM vector save/restore/reset/allocation APIs and provides thin inline wrappers around generic vector state helpers when `CONFIG_RISCV_ISA_V` is enabled, otherwise no-op stubs. It is the vector-state analogue of the FP header and depends on matching ISA exposure to actual save area allocation.

## `sources/bpf-next/arch/riscv/include/asm/kvm_vmid.h`
Defines the guest-stage VMID state and APIs for detecting VMID width, initializing/updating VMIDs, and handling version rollover. This is MMU/TLB coordination state where lockless reads and versioning semantics matter.

## `sources/bpf-next/arch/riscv/include/asm/linkage.h`
Defines simple function alignment directives for assembly. It is basic toolchain glue.

## `sources/bpf-next/arch/riscv/include/asm/membarrier.h`
Implements the arch hook for `membarrier` on `switch_mm`, issuing `smp_mb()` only when expedited membarrier states or sync-core semantics require it. The study point is the detailed scheduler/process-switch ordering argument in the comment; this is memory-model critical code.

## `sources/bpf-next/arch/riscv/include/asm/mman.h`
Provides `arch_calc_vm_prot_bits()`, forcing `PROT_WRITE` to imply `VM_READ|VM_WRITE` except that bare `VM_WRITE` is reserved for shadow stack semantics. This is small but user-ABI relevant for mmap permission translation.

## `sources/bpf-next/arch/riscv/include/asm/mmio.h`
Defines raw, unordered, relaxed, and ordered scalar MMIO accessors with endian conversion and explicit fence strategy for reads/writes. Dependencies are `fence.h` and `mmiowb.h`; study notes are the progression from `__raw_*` to `read*/write*` and the comment that RISC-V lacks implicit ordering between memory and IO spaces.

## `sources/bpf-next/arch/riscv/include/asm/mmiowb.h`
Defines `mmiowb()` as `fence o,w` and pulls in generic pending-write tracking. It is a tiny but important building block for ordered MMIO release under locks.

## `sources/bpf-next/arch/riscv/include/asm/mmu.h`
Defines `mm_context_t`, ASID/version extraction helpers, and the `create_pgd_mapping()` prototype, with fields for VDSO, icache stale masks, FDPIC state, flags, and optional pointer-masking length. This is central process address-space state; study notes are the split between MMU and no-MMU builds and the per-mm icache-flush coordination fields under SMP.

## `sources/bpf-next/arch/riscv/include/asm/mmu_context.h`
Declares `switch_mm()` and inline helpers for `activate_mm`, `init_new_context`, optional pointer untag mask, and `deactivate_mm`. Integration is scheduler/MM core; the main risks are ASID allocator/static-key behavior and correct resetting/locking of `pmlen` state for pointer masking.

## `sources/bpf-next/arch/riscv/include/asm/module.h`
Defines module arch helpers for GOT/PLT entry management, section tracking, and section lookup, including exact RV64 PLT instruction encodings (`auipc`/`ld`/`jalr`). This is binary relocation infrastructure; correctness depends on emitted instruction fields, GOT/PLT dedup lookup, and ELF section bookkeeping.

## `sources/bpf-next/arch/riscv/include/asm/module.lds.h`
Adds empty `.plt`, `.got`, and `.got.plt` output sections when module sections are enabled. It is linker-script integration for the relocation machinery above.

## `sources/bpf-next/arch/riscv/include/asm/numa.h`
Simple re-export of topology-aware generic NUMA support. It is a minimal integration header.

## `sources/bpf-next/arch/riscv/include/asm/page.h`
Defines core page and address-translation machinery: hugepage constants, `PAGE_OFFSET` policy, `pgd_t/pte_t/pgprot_t`, kernel mapping metadata, virtual/physical translation macros, and page/virt/pfn helpers. This is one of the most foundational ABI headers; study notes are the split linear-vs-kernel mapping offsets, debug-virtual overrides, and the fact that many later MM/TLB/macros assume these translations are exact.

## `sources/bpf-next/arch/riscv/include/asm/paravirt.h`
Declares paravirtual time init under `CONFIG_PARAVIRT`, otherwise a no-op. It is a narrow feature hook.

## `sources/bpf-next/arch/riscv/include/asm/pci.h`
Defines minimal PCI constants, optional NUMA bus-node helpers, and reuses generic PCI support, with `asm/io.h` as the arch IO dependency. It is conventional PCI arch glue.

## `sources/bpf-next/arch/riscv/include/asm/perf_event.h`
Adds perf/BPF register view and a helper macro to populate caller regs from current execution context. Integration is perf event sampling and BPF stack/introspection; the notable detail is that it sets `status = SR_PP` in synthesized caller regs.
