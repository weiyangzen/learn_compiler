## `sources/bpf-next/arch/x86/realmode/init.c`
Purpose: allocate, populate, relocate, and permission-harden the low-memory real-mode trampoline blob used for AP startup, wakeup, and reboot paths. Important symbols: `real_mode_header`, `trampoline_cr4_features`, `trampoline_pgd_entry`, `reserve_real_mode()`, `load_trampoline_pgtable()`, `setup_real_mode()`, `set_real_mode_permissions()`, `init_real_mode()`. Dependencies: memblock early allocation, `real_mode_blob`/`real_mode_relocs` from `rmpiggy.S`, x86 CR3/CR4/TLB helpers, SEV/SME helpers, boot page tables. Integration role: bridges build-time blob/linker metadata with runtime low-memory placement and page-table setup. Risks/study notes: ordering is critical; relocation and permission setup must happen after copying; encrypted-memory handling diverges for SME vs SEV; x86_64 path explicitly clears PCID and mirrors kernel PGD entries into the trampoline PGD.

## `sources/bpf-next/arch/x86/realmode/rm/Makefile`
Purpose: builds the standalone 16/32/64-bit realmode payload (`realmode.bin`) plus relocation metadata (`realmode.relocs`). Important configuration: `realmode-y`, `wakeup-objs`, `pasyms.h` generation from `nm`, linker-script dependency on `realmode.lds`, `arch/x86/tools/relocs --realmode`, and `REALMODE_CFLAGS` with `_SETUP/_WAKEUP`. Dependencies: GNU ld/objcopy/nm, `arch/x86/tools/relocs`, `realmode.lds.S`, `BITS`, ACPI sleep config. Integration role: produces the exact transport artifacts later embedded by `rmpiggy.S`. Risks/study notes: object link order matters for video probing; reloc extraction is ABI-critical because runtime relocation logic assumes a specific count+offset layout.

## `sources/bpf-next/arch/x86/realmode/rm/bioscall.S`
Purpose: thin wrapper that reuses `arch/x86/boot/bioscall.S` inside the realmode build. Dependencies/integration: inherits BIOS interrupt helpers used by wakeup/video code without duplicating source. Risks/study notes: behavior is defined entirely by the included boot implementation; any changes there affect both boot and realmode consumers.

## `sources/bpf-next/arch/x86/realmode/rm/copy.S`
Purpose: wrapper around `arch/x86/boot/copy.S` for low-level copy helpers in the realmode image. Dependencies/integration: shared boot-time assembly reused by wakeup/trampoline code. Risks/study notes: semantics come from the included file; address-size assumptions must remain compatible with the realmode link environment.

## `sources/bpf-next/arch/x86/realmode/rm/header.S`
Purpose: defines the immutable on-blob header consumed at runtime via `struct real_mode_header`. Important symbols: `real_mode_header`, `end_signature`, and address fields like `pa_text_start`, `pa_trampoline_header`, `pa_trampoline_pgd`, `pa_wakeup_start`. Dependencies: `pasyms.h`-derived `pa_*` symbols, config gates for AMD memory encryption, ACPI sleep, and x86_64. Integration role: the C-side setup code reads these physical offsets after relocation to find text, RO end, trampoline/wakeup headers, and reboot entrypoints. Risks/study notes: layout must match `asm/realmode.h` expectations exactly; this section is intentionally read-only.

## `sources/bpf-next/arch/x86/realmode/rm/realmode.h`
Purpose: minimal shared interface for the realmode blob. Important symbols: assembler macro `LJMPW_RM(to)` for explicit far jumps using `real_mode_seg`, and `REALMODE_END_SIGNATURE`. Integration role: used across assembly files and integrity checks in wakeup code. Risks/study notes: `LJMPW_RM` exists because gas cannot encode the needed relocatable segment form automatically.

## `sources/bpf-next/arch/x86/realmode/rm/realmode.lds.S`
Purpose: linker script defining exact section layout of the realmode ELF image. Important symbols: `real_mode_seg`, `pa_real_mode_base`, `pa_text_start`, `pa_ro_end`, `video_cards`, inclusion of generated `pasyms.h`. Dependencies: `PAGE_SIZE`, generated `pasyms.h`, section names emitted by assembly/C objects. Integration role: turns symbols into absolute/relative `pa_*` values later consumed by runtime relocation and by the reloc tool. Risks/study notes: section boundaries drive runtime permission split (`ro_end`, text start) and relocation typing; discards debug/note sections to keep payload minimal.

## `sources/bpf-next/arch/x86/realmode/rm/reboot.S`
Purpose: implements BIOS/APM reboot by transitioning from protected/long mode back to real mode and jumping to firmware reset vectors. Important symbols: `machine_real_restart_asm`, `machine_real_restart_idt`, `machine_real_restart_gdt`, `machine_real_restart_asm16`. Dependencies: CR0/CR3/MSR_EFER manipulation, GDT/IDT descriptors, `LJMPW_RM`, x86_64 trampoline GDT selector constants. Integration role: exported through the realmode header for kernel reboot paths. Risks/study notes: this is fragile mode-transition code; ordering around disabling paging and far jumps is architecturally required, and x86_64 must explicitly clear long mode state.

## `sources/bpf-next/arch/x86/realmode/rm/regs.c`
Purpose: wrapper around `arch/x86/boot/regs.c`. Integration role: reuses boot register helper code in the realmode payload. Risks/study notes: all semantics live in the included boot source.

## `sources/bpf-next/arch/x86/realmode/rm/stack.S`
Purpose: reserves shared heap and stack storage for the realmode environment. Important symbols: `HEAP`, `heap_end`, `rm_heap`, `rm_stack`, `rm_stack_end`. Integration role: consumed by trampoline and wakeup code for temporary workspace before normal kernel stacks exist. Risks/study notes: sizes are fixed at 2 KiB each, so deep call chains or added state here are sensitive.

## `sources/bpf-next/arch/x86/realmode/rm/trampoline_32.S`
Purpose: 32-bit AP startup trampoline from real mode into protected mode, then into kernel 32-bit startup. Important symbols: `trampoline_start`, `startup_32`, `trampoline_header` with `tr_start` and `tr_gdt`. Dependencies: `LJMPW_RM`, IDT/GDT descriptors, `pa_startup_32`, shared `trampoline_common.S`. Integration role: runtime C code fills `trampoline_header` so APs can jump into `startup_32_smp`. Risks/study notes: stackless entry and 16-bit operand-size constraints explain explicit `lgdtl`/`lidtl` usage.

## `sources/bpf-next/arch/x86/realmode/rm/trampoline_64.S`
Purpose: 64-bit AP trampoline supporting entry from real mode and direct 64-bit BIOS handoff, with optional SEV-ES alternate entry. Important symbols: `trampoline_start`, `sev_es_trampoline_start`, `startup_32`, `startup_64`, `trampoline_start64`, `pa_trampoline_compat`, `trampoline_pgd`, `trampoline_header` (`tr_start`, `tr_efer`, `tr_cr4`, `tr_flags`, `tr_lock`). Dependencies: `verify_cpu.S`, CR0/CR3/CR4/MSR_EFER, paging-mode transitions, SME/SEV flags, shared IDT data. Integration role: central AP bring-up path for x86_64, parameterized by C-side initialization of header fields and trampoline PGD. Risks/study notes: file explicitly forbids relocations in certain paths; locking protects shared realmode stack; TDX/SEV/LA57 compatibility logic makes this highly configuration-sensitive.

## `sources/bpf-next/arch/x86/realmode/rm/trampoline_common.S`
Purpose: defines a minimal zeroed IDT descriptor used by both 32-bit and 64-bit trampoline code. Important symbol: `tr_idt`. Integration role: common fault-handling baseline during early AP transitions. Risks/study notes: intentionally sized to satisfy both 32-bit and 64-bit bootloader handoff expectations.

## `sources/bpf-next/arch/x86/realmode/rm/video-bios.c`
Purpose: wrapper around `arch/x86/boot/video-bios.c`. Integration role: brings BIOS-backed video mode helpers into ACPI wakeup payload. Risks/study notes: behavior lives in included boot source.

## `sources/bpf-next/arch/x86/realmode/rm/video-mode.c`
Purpose: wrapper around `arch/x86/boot/video-mode.c` for mode selection logic during wakeup. Integration role: used when wakeup code restores video mode. Risks/study notes: linked ordering with other video objects matters per Makefile.

## `sources/bpf-next/arch/x86/realmode/rm/video-vesa.c`
Purpose: wrapper around `arch/x86/boot/video-vesa.c`. Integration role: VESA probing/setting in wakeup path. Risks/study notes: link order after VGA is intentional.

## `sources/bpf-next/arch/x86/realmode/rm/video-vga.c`
Purpose: wrapper around `arch/x86/boot/video-vga.c`. Integration role: first hardware-specific video probe in the wakeup blob. Risks/study notes: Makefile explicitly requires it to be first among video drivers.

## `sources/bpf-next/arch/x86/realmode/rm/wakemain.c`
Purpose: small C entrypoint for ACPI wakeup auxiliary work such as speaker beeps, BIOS quirks, and video reinit. Important symbols: `main()`, `send_morse()`, `beep()`, `pio_ops`. Dependencies: `wakeup_header`, boot I/O ops, BIOS video helpers. Integration role: called from `wakeup_asm.S` after minimal environment setup and header validation. Risks/study notes: loops and port I/O assume realmode execution; flag-driven behavior is opaque unless paired with wakeup header producers.

## `sources/bpf-next/arch/x86/realmode/rm/wakeup.h`
Purpose: C/asm contract for the ACPI wakeup header stored in the realmode image. Important symbols: `struct wakeup_header`, `WAKEUP_HEADER_SIGNATURE`, behavior-bit macros. Dependencies: exact packed layout must match `wakeup_asm.S`. Integration role: kernel fills resume state, wakeup code validates and consumes it. Risks/study notes: packed cross-language structs are ABI; field order cannot drift.

## `sources/bpf-next/arch/x86/realmode/rm/wakeup_asm.S`
Purpose: ACPI wakeup realmode/protected-mode stub that normalizes segment state, validates headers, optionally runs C helpers, restores machine state, and jumps back into kernel resume code. Important symbols: `wakeup_header`, `wakeup_start`, `wakeup_gdt`, `.Lwakeup_idt`. Dependencies: `main()` from `wakemain.c`, realmode end signature, saved CR0/CR3/CR4/EFER/MISC_ENABLE values, trampoline on x86_64. Integration role: first code executed on S3 resume from firmware. Risks/study notes: must tolerate broken BIOS PM->RM transitions; mixes 16-bit and 32-bit state restoration; x86_32 and x86_64 resume diverge sharply.

## `sources/bpf-next/arch/x86/realmode/rmpiggy.S`
Purpose: embeds the generated `realmode.bin` and `realmode.relocs` as kernel init-data symbols. Important symbols: `real_mode_blob`, `real_mode_blob_end`, `real_mode_relocs`. Integration role: transport object consumed by `init.c` at runtime. Risks/study notes: build-path coupling is strict; incorrect artifact generation breaks all realmode relocation.

## `sources/bpf-next/arch/x86/tools/Makefile`
Purpose: builds x86 host-side analysis tools/tests: `relocs`, `vdso2c`, `insn_decoder_test`, `insn_sanity`, plus a `posttest` target. Important configuration: `HOSTCFLAGS_*`, `HOST_EXTRACFLAGS`, 32/64-bit mode flags for tests, dependency on `vmlinux` for decoder validation. Integration role: provides build-time utilities for relocation extraction, vDSO image conversion, and instruction-decoder validation. Risks/study notes: these are host tools, not target code; include paths pull from both source and generated tables.

## `sources/bpf-next/arch/x86/tools/cpufeaturemasks.awk`
Purpose: generates compile-time required/disabled CPU feature bitmask macros from `cpufeatures.h` plus `.config`. Important logic: builds `feats[]`, `featstat[]`, emits `*_MASKn` and `*_MASK_BIT_SET(x)`. Dependencies: assumes two input files in order and fixed macro naming conventions. Integration role: converts config-time feature selections into consumable C header constants. Risks/study notes: assumes every capability word has at least one feature; AWK numeric behavior and input ordering matter.

## `sources/bpf-next/arch/x86/tools/gen-insn-attr-x86.awk`
Purpose: parses the x86 opcode map text and emits dense instruction-attribute tables for the instruction decoder. Important logic: table state machines for primary/escape/group/AVX/XOP tables, operand-to-flag conversion, prefix variants, emitted `inat_*_tables`. Dependencies: x86-opcode-map textual grammar and `inat` flag macros. Integration role: source generator feeding disassembler/decoder tables used in kernel and tests. Risks/study notes: this script encodes ISA semantics; parse errors are fatal, and prefix-variant handling is subtle.

## `sources/bpf-next/arch/x86/tools/insn_decoder_test.c`
Purpose: validates `insn_decode()` length decoding against objdump output. Important symbols: `parse_args()`, `dump_insn()`, `main()`, `x86_64` mode selection. Dependencies: reformatted objdump stream, inlined `inat.c`/`insn.c`, `linux/kallsyms.h` for buffer sizing. Integration role: regression test for decoder correctness against real binaries. Risks/study notes: only checks decoded length vs disassembly byte count; malformed input exits hard.

## `sources/bpf-next/arch/x86/tools/insn_sanity.c`
Purpose: fuzz/sanity test for the x86 instruction decoder, checking it does not read beyond buffer bounds. Important symbols: seed/input handling, `generate_insn()`, `dump_stream()`, `host_fp_size` not involved here. Dependencies: `insn_decode()`, random or file-fed byte streams, `MAX_INSN_SIZE`. Integration role: robustness test complementing the objdump-based correctness test. Risks/study notes: it is checking memory-safety range assumptions more than semantic decode correctness.

## `sources/bpf-next/arch/x86/tools/objdump_reformat.awk`
Purpose: converts `objdump -d` output into a compact line-oriented byte stream consumed by `insn_decoder_test`. Important logic: merges continuation lines, drops bad/prefix-only lines, splits `fwait` prefix out of combined instructions. Dependencies: objdump text formatting conventions. Integration role: normalization layer between binutils disassembly and test harness. Risks/study notes: brittle to objdump format changes; regex list defines what gets filtered.

## `sources/bpf-next/arch/x86/tools/relocs.c`
Purpose: core ELF relocation parser/emitter used by both 32-bit and 64-bit `relocs` tools, with special handling for realmode binaries. Important symbols: ELF-generic macros, `struct relocs`, `regex_init()`, `walk_relocs()`, `do_reloc32/64/real`, `emit_relocs()`, `process_*()`. Dependencies: `relocs.h`, ELF class wrappers from `relocs_32.c`/`relocs_64.c`, regex-based symbol classification, little-endian helpers. Integration role: extracts relocation offsets for kernel decompression/relocation and realmode runtime relocation. Risks/study notes: realmode mode distinguishes 16-bit segment relocations vs linear relocations; whitelist regexes are security/correctness sensitive because they suppress fatal absolute-relocation warnings.

## `sources/bpf-next/arch/x86/tools/relocs.h`
Purpose: shared declarations and utility includes for relocation host tools. Important symbols: `enum symtype`, `process_32()`, `process_64()`, `die()`, `ARRAY_SIZE`. Dependencies: libc, `<elf.h>`, regex, endian helpers. Integration role: common ABI between wrapper front-end and ELF-class-specific implementations. Risks/study notes: symbol-type enum semantics must stay aligned with regex tables in `relocs.c`.

## `sources/bpf-next/arch/x86/tools/relocs_32.c`
Purpose: instantiates `relocs.c` for 32-bit ELF (`EM_386`, `SHT_REL`). Important configuration: `ELF_BITS 32`, `Elf_Rel` aliasing, ELF accessor macros. Integration role: handles kernel image and realmode relocation extraction for 32-bit objects. Risks/study notes: behavior is mostly inherited from `relocs.c`; class-specific macro values are the meaningful part.

## `sources/bpf-next/arch/x86/tools/relocs_64.c`
Purpose: instantiates `relocs.c` for 64-bit ELF (`EM_X86_64`, `SHT_RELA`). Important configuration: `ELF_BITS 64`, `Elf64_Rela`, 64-bit relocation accessors. Integration role: extracts relocations from 64-bit kernel images. Risks/study notes: realmode extraction is explicitly invalid here.

## `sources/bpf-next/arch/x86/tools/relocs_common.c`
Purpose: CLI front-end for the `relocs` host tool. Important symbols: `main()`, option parsing for `--abs-syms`, `--abs-relocs`, `--reloc-info`, `--text`, `--realmode`, ELF-class dispatch via `e_ident`. Dependencies: `process_32/64()`. Integration role: makes the shared relocation engine usable from Kbuild rules. Risks/study notes: option combinations are minimal and strict; file is opened in text mode but consumed as binary ELF.

## `sources/bpf-next/arch/x86/tools/vdso2c.c`
Purpose: host tool that converts stripped/unstripped vDSO ELF images into either a raw `.so` or generated C source describing a `struct vdso_image`. Important symbols: `required_syms[]`, endian access macros, `go()`, `map_input()`, `main()`. Dependencies: `vdso2c.h` included twice for 32/64-bit specializations, ELF parsing, raw/stripped inputs. Integration role: packages vDSO content and metadata for kernel embedding. Risks/study notes: rejects any dynamic relocations; relies on section and symbol tables in the unstripped input for metadata extraction.

## `sources/bpf-next/arch/x86/tools/vdso2c.h`
Purpose: template implementation included by `vdso2c.c` for both ELF32 and ELF64. Important logic: `copy()`, `extract()`, `go()`, PT_LOAD/PT_DYNAMIC validation, symbol extraction, optional emission of `altinstructions` and exception tables. Dependencies: endian helpers/macros supplied by includer, `required_syms[]`, `struct vdso_image`. Integration role: actual ELF walker and C generator behind `vdso2c`. Risks/study notes: assumes one PT_LOAD at offset 0 and no relocations; symbol values may be negative/prelinked, so signed-width handling is deliberate.

## `sources/bpf-next/arch/x86/um/Kconfig`
Purpose: defines UML x86 architecture Kconfig options and 32/64-bit split. Important symbols/config: `UML_X86`, `64BIT`, `X86_32`, `X86_64`, `ARCH_HAS_SC_SIGNALS`, architecture selects. Dependencies: `arch/x86/Kconfig.cpu`, host subarch string. Integration role: drives all later `BITS` and feature-specific build paths. Risks/study notes: 64-bit default depends on `SUBARCH`, not runtime probing.

## `sources/bpf-next/arch/x86/um/Makefile`
Purpose: top-level UML x86 object selection and generated-offsets setup. Important configuration: `BITS`, `obj-y` split by `CONFIG_X86_32`, `subarch-y`, `user-offsets.s` -> `include/generated/user_constants.h`, `CFLAGS_stub_segv.o`. Dependencies: `arch/um/scripts/Makefile.rules`, generated offsets, module config. Integration role: ties together per-bitness UML core, host OS glue, and vDSO support. Risks/study notes: many headers rely on generated `user_constants.h`; build-order matters.

## `sources/bpf-next/arch/x86/um/asm/apic.h`
Purpose: empty placeholder APIC header for UML x86. Integration role: satisfies include expectations from generic/x86 code without exposing APIC functionality. Risks/study notes: intentionally no API; callers must not assume hardware APIC support exists under UML.

## `sources/bpf-next/arch/x86/um/asm/arch_hweight.h`
Purpose: delegates hweight/popcount helpers to generic bitops implementation. Integration role: UML-specific wrapper to match asm include structure. Risks/study notes: no local behavior.

## `sources/bpf-next/arch/x86/um/asm/barrier.h`
Purpose: defines memory barriers for UML x86 with 32-bit alternative patching and direct fence instructions on 64-bit. Important symbols: `mb()`, `rmb()`, `wmb()`. Dependencies: CPU features, `alternative()` machinery, generic barriers. Integration role: concurrency primitive layer for UML kernel code. Risks/study notes: 32-bit barriers may patch from locked stack ops to SSE fences depending on CPU capabilities.

## `sources/bpf-next/arch/x86/um/asm/checksum.h`
Purpose: x86 UML checksum API and inline implementations for fold/pseudo-header/IP header checksum helpers. Important symbols: `csum_partial`, `csum_fold`, `csum_tcpudp_nofold`, `csum_tcpudp_magic`, `ip_fast_csum`. Dependencies: arch-specific 32/64 subheaders, inline asm, networking types. Integration role: architecture backend for networking checksum operations in UML. Risks/study notes: inline asm assumes x86 register semantics; 32-bit and 64-bit divergence is deferred to subheaders.

## `sources/bpf-next/arch/x86/um/asm/checksum_32.h`
Purpose: 32-bit-specific helpers for IP and IPv6 checksum computation. Important symbols: `ip_compute_csum()`, `csum_ipv6_magic()`. Dependencies: `htonl`, inline asm carry chains. Integration role: completes checksum backend for 32-bit UML. Risks/study notes: relies on exact operand constraints; whitespace/comments show older style code.

## `sources/bpf-next/arch/x86/um/asm/checksum_64.h`
Purpose: 64-bit-specific checksum support. Important symbols: `add32_with_carry()`, external `ip_compute_csum()`. Integration role: thin 64-bit backend, delegating some implementation elsewhere. Risks/study notes: much less self-contained than 32-bit version; only visible local logic is helper carry accumulation.

## `sources/bpf-next/arch/x86/um/asm/desc.h`
Purpose: provides `LDT_empty()` predicate needed by UML TLS code. Integration role: minimal descriptor helper lifted from i386 headers. Risks/study notes: comments state broader asm desc support is intentionally omitted.

## `sources/bpf-next/arch/x86/um/asm/elf.h`
Purpose: defines UML x86 ELF ABI hooks for both 32-bit and 64-bit modes. Important symbols: relocation constants, `elf_check_arch`, `ELF_PLAT_INIT`, `ELF_CORE_COPY_REGS`, `ARCH_DLINFO`, `ELF_PLATFORM`, `ELF_HWCAP`. Dependencies: `asm/user.h`, `skas.h`, task register layout macros, `um_vdso_addr` on x86_64. Integration role: core ELF loading/core-dump personality for UML. Risks/study notes: 64-bit path exposes vDSO additional-page plumbing; register-copy macros are ABI-critical for core dumps.

## `sources/bpf-next/arch/x86/um/asm/irq_vectors.h`
Purpose: empty IRQ-vectors placeholder for UML x86. Integration role: satisfies include contracts where hardware IRQ vector tables are irrelevant. Risks/study notes: no local definitions.

## `sources/bpf-next/arch/x86/um/asm/processor.h`
Purpose: common processor/thread helpers for UML x86. Important symbols: `KSTK_EIP/ESP/EBP`, `ARCH_IS_STACKGROW`, `native_pause()`, `cpu_relax()`, `task_pt_regs()`. Dependencies: time-travel mode, `faultinfo`, per-bitness processor headers, generic processor helpers. Integration role: architecture glue for thread state access and spin-wait behavior. Risks/study notes: `cpu_relax()` is altered for time-travel modes, which is a UML-specific semantic change.

## `sources/bpf-next/arch/x86/um/asm/processor_32.h`
Purpose: 32-bit UML arch-thread definition including TLS descriptors and debug regs. Important symbols: `struct uml_tls_struct`, `struct arch_thread`, `INIT_ARCH_THREAD`, `arch_flush_thread()`, `arch_copy_thread()`, `current_sp/bp()`. Dependencies: `asm/ldt.h`, `faultinfo`, `host_has_cmov`. Integration role: per-thread state container used by ptrace/TLS/signal paths. Risks/study notes: TLS array state (`present`, `flushed`) is central to deferred host TLS synchronization.

## `sources/bpf-next/arch/x86/um/asm/processor_64.h`
Purpose: 64-bit UML arch-thread definition with debug regs and faultinfo only. Important symbols: `struct arch_thread`, `INIT_ARCH_THREAD`, empty flush/copy hooks. Integration role: simpler per-thread state because x86_64 uses FS/GS base in saved register set instead of TLS descriptors. Risks/study notes: empty copy/flush is intentional; TLS semantics live elsewhere.

## `sources/bpf-next/arch/x86/um/asm/ptrace.h`
Purpose: common ptrace/register-access API for UML x86. Important symbols: regset enum, `PT_REGS_*` accessors, `regs_return_value()`, 32-bit TLS ptrace hooks, 64-bit `arch_prctl()` declaration. Dependencies: `asm/ptrace-generic.h`, `sysdep` register macros. Integration role: central abstraction layer used by signal, ptrace, sysrq, ELF, and syscall code. Risks/study notes: split between 32-bit and 64-bit includes changes available regsets and helper APIs.

## `sources/bpf-next/arch/x86/um/asm/required-features.h`
Purpose: empty stub header satisfying x86 asm include expectations for required CPU features. Integration role: keeps shared headers building under UML without advertising hardware requirements. Risks/study notes: intentionally no content.

## `sources/bpf-next/arch/x86/um/asm/segment.h`
Purpose: exports TLS GDT slot bounds for UML. Important symbols: `GDT_ENTRY_TLS_ENTRIES`, `GDT_ENTRY_TLS_MIN/MAX`, `host_gdt_entry_tls_min`. Integration role: used by TLS management and thread setup. Risks/study notes: minimum slot is discovered from host in 32-bit UML, not a fixed compile-time constant.

## `sources/bpf-next/arch/x86/um/asm/spinlock.h`
Purpose: selects queued spinlock/RW lock implementations for UML x86. Integration role: thin include wrapper over generic x86 queued lock code. Risks/study notes: no local behavior.

## `sources/bpf-next/arch/x86/um/asm/syscall.h`
Purpose: defines UML syscall table type and audit architecture reporting. Important symbols: `sys_call_ptr_t`, `sys_call_table[]`, `syscall_get_arch()`. Dependencies: generic syscall helpers and audit constants. Integration role: shared ABI for syscall table compilation and tracing. Risks/study notes: syscall function prototype is fully untyped as six `unsigned long` args, matching table generation style.

## `sources/bpf-next/arch/x86/um/asm/vm-flags.h`
Purpose: architecture-specific default VMA flags for UML x86. Important config: `VMA_DATA_DEFAULT_FLAGS` on 32-bit, `VMA_STACK_DEFAULT_FLAGS` on 64-bit. Integration role: affects mmap/stack VMA semantics. Risks/study notes: 32/64-bit defaults differ because 64-bit explicitly composes stack grow-down flags.

## `sources/bpf-next/arch/x86/um/bugs_32.c`
Purpose: early host capability probe for `cmov` and SIGILL diagnosis during UML boot. Important symbols: `host_has_cmov`, `arch_check_bugs()`, `arch_examine_signal()`. Dependencies: signals, `setjmp`/`longjmp`, register accessors, init PID heuristic. Integration role: converts host CPU mismatch into actionable UML boot diagnostics. Risks/study notes: uses runtime execution of `cmov` as detection; signal-path diagnosis only targets init SIGILL.

## `sources/bpf-next/arch/x86/um/bugs_64.c`
Purpose: empty 64-bit stubs for bug checks and signal examination. Integration role: preserves architecture hook shape without special handling. Risks/study notes: no host capability validation here.

## `sources/bpf-next/arch/x86/um/delay.c`
Purpose: UML x86 delay-loop implementation exported to generic delay APIs. Important symbols: `__delay`, `__const_udelay`, `__udelay`, `__ndelay`. Dependencies: `loops_per_jiffy`, `HZ`, x86 inline asm. Integration role: architecture backend for busy-wait delays. Risks/study notes: timing is still loop-based and approximate; math constants encode fixed-point scaling.

## `sources/bpf-next/arch/x86/um/fault.c`
Purpose: exception-table based fault fixup for UML. Important symbols: `arch_fixup()`, opaque `search_exception_tables()`. Integration role: maps faulting instruction addresses to recovery fixups in copied regs. Risks/study notes: very small wrapper, but correctness depends on exception-table generation elsewhere.

## `sources/bpf-next/arch/x86/um/mem_64.c`
Purpose: labels the vDSO mapping in `/proc`-style VMA naming for 64-bit UML. Important symbol: `arch_vma_name()`. Dependencies: `um_vdso_addr`. Integration role: user-visible identification of the special mapping. Risks/study notes: only present for 64-bit because only that path in this subset defines a UML vDSO.

## `sources/bpf-next/arch/x86/um/os-Linux/Makefile`
Purpose: builds Linux-host-specific UML x86 glue objects, with TLS support only for 32-bit. Integration role: separates host OS interactions from generic UML architecture code. Risks/study notes: `USER_OBJS` indicates some objects participate in userspace-side build rules too.

## `sources/bpf-next/arch/x86/um/os-Linux/mcontext.c`
Purpose: translates between host `ucontext_t`/`mcontext_t` and UML `uml_pt_regs`, including FP/XSTATE save/restore and seccomp stub synchronization data. Important symbols: `get_regs_from_mc()`, `get_mc_from_regs()`, `get_stub_state()`, `set_stub_state()`, `get_fpstate()`, `mc_set_rip()`. Dependencies: host libc mcontext layouts, x86 sigcontext/fpstate types, generated offsets, `host_fp_size`, stub shared data. Integration role: core bridge for signal delivery, ptrace stubs, and seccomp-assisted execution. Risks/study notes: this is ABI-dense and bitness-sensitive; XSTATE magic validation and 32-bit legacy i387 conversions are major correctness points.

## `sources/bpf-next/arch/x86/um/os-Linux/registers.c`
Purpose: host ptrace register-set discovery and FP register get/set helpers. Important symbols: `get_fp_registers()`, `put_fp_registers()`, `arch_init_registers()`, `host_fp_size`, `get_thread_reg()`. Dependencies: `PTRACE_GETREGSET/SETREGSET`, `NT_X86_XSTATE` fallback logic, `jmp_buf` layout, host libc register names. Integration role: initializes how much FP/XSTATE UML can mirror and provides low-level host register access. Risks/study notes: probes host support dynamically; uses a very large temporary mapping to let kernel report actual regset size.

## `sources/bpf-next/arch/x86/um/os-Linux/tls.c`
Purpose: Linux-host helpers for thread-area TLS via syscalls/ptrace on 32-bit style descriptors. Important symbols: `check_host_supports_tls()`, `os_set_thread_area()`, `os_get_thread_area()`. Dependencies: `__NR_get_thread_area`, ptrace thread-area requests, `user_desc_t`. Integration role: host-facing backend used by UML TLS management. Risks/study notes: host TLS GDT slot base varies between i386 and x86_64 compat mode and is probed at runtime.

## `sources/bpf-next/arch/x86/um/ptrace.c`
Purpose: defines UML user-regset view and shared general/FP/XSTATE regset get/set operations; also handles 32-bit i387<->fxsave conversions. Important symbols: `twd_i387_to_fxsr()`, `twd_fxsr_to_i387()`, `genregs_get/set()`, `generic_fpregs_get/set()`, `uml_regsets[]`, `task_user_regset_view()`, `init_regset_xstate_info()`. Dependencies: `host_fp_size`, `getreg()/putreg()`, regset APIs, bitness-specific FP structures. Integration role: central ptrace/core-dump register export layer. Risks/study notes: legacy FP regset is only for 32-bit compatibility and signal frames; XSTATE regset length is patched at init from host capabilities.

## `sources/bpf-next/arch/x86/um/ptrace_32.c`
Purpose: 32-bit UML ptrace backend for register access, debug regs, and FP regset requests. Important symbols: `arch_switch_to()`, `putreg()`, `getreg()`, `poke_user()`, `peek_user()`, `subarch_ptrace()`, `FLAG_MASK`, `reg_offsets[]`. Dependencies: TLS switch support, host/user register ABI offsets, regset copy helpers. Integration role: implements `PTRACE_PEEKUSR/POKEUSR`-style semantics and context switch TLS flushing for 32-bit UML. Risks/study notes: segment selector validation is strict; debugreg indices 4/5 are rejected.

## `sources/bpf-next/arch/x86/um/ptrace_64.c`
Purpose: 64-bit UML ptrace backend for register access and `PTRACE_ARCH_PRCTL`. Important symbols: `putreg()`, `getreg()`, `poke_user()`, `peek_user()`, `subarch_ptrace()`, `FLAG_MASK`, `reg_offsets[]`. Dependencies: x86_64 ptrace ABI, `arch_prctl()`, regset helpers. Integration role: user-visible register mutation layer for 64-bit UML tasks. Risks/study notes: FS/GS base values are range-validated; address alignment checks still use 4-byte granularity even on 64-bit paths, mirroring existing ptrace ABI expectations.

## `sources/bpf-next/arch/x86/um/ptrace_user.c`
Purpose: userspace-side thin wrappers for `PTRACE_GETREGS` and `PTRACE_SETREGS`. Integration role: host-side support library used by UML control code. Risks/study notes: simple errno-negating wrappers only.

## `sources/bpf-next/arch/x86/um/setjmp_32.S`
Purpose: 32-bit kernel-local `setjmp`/`longjmp` preserving callee-saved state and return address. Important symbols: `kernel_setjmp`, `kernel_longjmp`. Dependencies: expected `jmp_buf` layout documented in comments. Integration role: used by early fault/bug probing and potentially other non-local control flows. Risks/study notes: stack/return-address handling is delicate; `_REGPARM` calling convention is supported.

## `sources/bpf-next/arch/x86/um/setjmp_64.S`
Purpose: 64-bit kernel-local `setjmp`/`longjmp`. Important symbols: `kernel_setjmp`, `kernel_longjmp`. Dependencies: fixed `jmp_buf` layout with saved `rbx/rsp/rbp/r12-r15/rip`. Integration role: same control-flow primitive as 32-bit variant. Risks/study notes: no personality or unwind metadata; intended for internal control recovery only.

## `sources/bpf-next/arch/x86/um/shared/sysdep/archsetjmp.h`
Purpose: selects bitness-specific `jmp_buf` definition and declares `get_thread_reg()`. Integration role: shared header used by host/userspace-facing UML code. Risks/study notes: depends on host compile target (`__i386__`), not guest config symbol.

## `sources/bpf-next/arch/x86/um/shared/sysdep/archsetjmp_32.h`
Purpose: defines 32-bit `jmp_buf` field layout and `JB_IP/JB_SP` names. Integration role: matches assembly in `setjmp_32.S` and `get_thread_reg()`. Risks/study notes: layout is ABI for any code peeking directly into saved contexts.

## `sources/bpf-next/arch/x86/um/shared/sysdep/archsetjmp_64.h`
Purpose: defines 64-bit `jmp_buf` field layout and IP/SP field names. Integration role: pairs with `setjmp_64.S` and host register extraction. Risks/study notes: same ABI sensitivity as 32-bit version.

## `sources/bpf-next/arch/x86/um/shared/sysdep/faultinfo.h`
Purpose: selects bitness-specific `faultinfo` definition. Integration role: shared abstraction for trap metadata carried in UML regs/state. Risks/study notes: both variants are structurally similar here.

## `sources/bpf-next/arch/x86/um/shared/sysdep/faultinfo_32.h`
Purpose: defines 32-bit fault metadata and helpers. Important symbols: `struct faultinfo`, `FAULT_WRITE`, `FAULT_ADDRESS`, `SEGV_IS_FIXABLE`, `PTRACE_FULL_FAULTINFO`, `___backtrack_faulted`. Integration role: used in signal/stub fault capture and kernel nofault backtracking. Risks/study notes: trap info is richer than legacy ptrace-provided state, hence comments about missing `trap_no`.

## `sources/bpf-next/arch/x86/um/shared/sysdep/faultinfo_64.h`
Purpose: 64-bit counterpart of `faultinfo_32.h`. Important differences: `PTRACE_FULL_FAULTINFO 1`, 64-bit inline asm in `___backtrack_faulted`. Integration role: same as 32-bit. Risks/study notes: host ptrace is expected to provide full fault info on x86_64.

## `sources/bpf-next/arch/x86/um/shared/sysdep/mcontext.h`
Purpose: shared declarations and macro to extract `faultinfo` from host `mcontext_t`. Important symbols: `GET_FAULTINFO_FROM_MC`, state conversion function declarations. Integration role: header contract between stubs, signal code, and `os-Linux/mcontext.c`. Risks/study notes: 32-bit uses direct `cr2`; 64-bit reads it from `gregs[REG_CR2]`.

## `sources/bpf-next/arch/x86/um/shared/sysdep/ptrace.h`
Purpose: defines the host-register-array layout abstraction backing UML register access. Important symbols: `MAX_REG_OFFSET/NR`, `REGS_*`, `UPT_*`, `struct uml_pt_regs`, `host_fp_size`, `arch_init_registers()`. Dependencies: generated `user_constants.h`, bitness-specific ptrace headers. Integration role: core shared representation used across signal, ptrace, syscall, and stub code. Risks/study notes: `uml_pt_regs` carries variably sized FP state tail storage, so allocation sizing elsewhere is important.

## `sources/bpf-next/arch/x86/um/shared/sysdep/ptrace_32.h`
Purpose: maps syscall argument positions for 32-bit UML from register state. Integration role: common helper macros for syscall tracing/emulation. Risks/study notes: straightforward ABI mapping.

## `sources/bpf-next/arch/x86/um/shared/sysdep/ptrace_64.h`
Purpose: extends shared ptrace macros for x86_64-specific registers and syscall argument mapping. Important symbols: `HOST_FS_BASE`, `HOST_GS_BASE`, segment aliases if libc lacks them, `UPT_R8..R15`, syscall arg macros. Integration role: glue between generated host offsets and generic UML code. Risks/study notes: local fallback definitions compensate for missing libc ptrace ABI constants.

## `sources/bpf-next/arch/x86/um/shared/sysdep/ptrace_user.h`
Purpose: user-space-side register index helpers and ptrace constant compatibility. Important symbols: `PT_OFFSET`, `PT_SYSCALL_NR_OFFSET`, `REGS_IP_INDEX`, `PTRACE_SYSEMU_SINGLESTEP` fallback. Integration role: supports host-side ptrace control code and stub tooling. Risks/study notes: generated offsets must match actual host `struct user_regs_struct`.

## `sources/bpf-next/arch/x86/um/shared/sysdep/stub-data.h`
Purpose: defines per-architecture extra state stored in the UML seccomp/signal stub shared page. Important symbols: `struct stub_data_arch`, `STUB_SYNC_FS_BASE/GS_BASE` on x86_64, TLS array on i386. Integration role: bridge for deferred host thread-state synchronization when returning from stubs. Risks/study notes: layout is shared memory ABI between kernel and stub code.

## `sources/bpf-next/arch/x86/um/shared/sysdep/stub.h`
Purpose: common include aggregator for architecture-specific UML signal/syscall stubs. Dependencies: syscall numbers, memory layout, `stub-data.h`, selected `stub_32.h`/`stub_64.h`. Integration role: front door for stub implementations like `stub_segv.c`. Risks/study notes: no logic itself; composition header.

## `sources/bpf-next/arch/x86/um/shared/sysdep/stub_32.h`
Purpose: 32-bit inline-asm syscall/trap helpers and stub utility routines. Important symbols: `stub_syscall0..6`, `trap_myself()`, `get_stub_data()`, `stub_start()`, `stub_seccomp_restore_state()`, `STUB_MMAP_NR`, `MMAP_OFFSET`. Dependencies: `int $0x80`, generated offsets, `struct stub_data_arch`. Integration role: executes host syscalls directly from stub context and restores deferred TLS updates. Risks/study notes: `stub_syscall6()` must juggle `%ebp`; `get_stub_data()` derives page-local shared storage via PC-relative trickery.

## `sources/bpf-next/arch/x86/um/shared/sysdep/stub_64.h`
Purpose: 64-bit counterpart for stub syscalls and state restoration. Important symbols: `stub_syscall0..6`, `trap_myself()`, `get_stub_data()`, `stub_start()`, `stub_seccomp_restore_state()`. Dependencies: `syscall` ABI, `ARCH_SET_FS/GS`, generated offsets. Integration role: direct host syscall execution from stubs and deferred FS/GS base restoration. Risks/study notes: clobber lists and manual `r10/r8/r9` setup are ABI-critical.

## `sources/bpf-next/arch/x86/um/shared/sysdep/tls.h`
Purpose: declares host/user `user_desc_t` abstraction and TLS helper APIs. Important symbols: `user_desc_t`, `os_set_thread_area()`, `os_get_thread_area()`, `GDT_ENTRY_TLS_MIN_I386`, `GDT_ENTRY_TLS_MIN_X86_64`. Integration role: shared contract between host TLS backend and guest-visible TLS management. Risks/study notes: dual definition under `__UM_HOST__` avoids libc/kernel header conflicts.

## `sources/bpf-next/arch/x86/um/signal.c`
Purpose: implements UML signal frame setup and `sigreturn`/`rt_sigreturn` restore logic for x86_32 and x86_64, including FP/XSTATE marshalling. Important symbols: `copy_sc_from_user()`, `copy_sc_to_user()`, `setup_signal_stack_sc()`, `setup_signal_stack_si()`, `SYSCALL_DEFINE0(sigreturn)`, `SYSCALL_DEFINE0(rt_sigreturn)`. Dependencies: `host_fp_size`, regset copy helpers, sigframe/ucontext types, `faultinfo`, per-bitness ABI rules. Integration role: core user-signal delivery/return path for UML tasks. Risks/study notes: signal-frame ABI is extremely brittle; 32-bit keeps historical restorer opcodes for GDB signature matching even though the kernel does not use them functionally.

## `sources/bpf-next/arch/x86/um/stub_segv.c`
Purpose: seccomp/signal stub SIGSEGV handler that captures host fault info into shared stub data and traps back to UML control. Important symbols: `stub_segv_handler()`, `GET_FAULTINFO_FROM_MC()`, `trap_myself()`. Dependencies: shared stub page and host `ucontext_t`. Integration role: minimal trampoline from host fault to UML kernel-side recovery. Risks/study notes: placed in `.__syscall_stub` section, so section placement matters for stub mapping/execution.

## `sources/bpf-next/arch/x86/um/sys_call_table_32.c`
Purpose: builds the 32-bit UML syscall dispatch table from generic x86 syscall lists with UML-specific omissions. Important configuration: stubs out `sys_iopl`, `sys_ioperm`, `sys_vm86old`, `sys_vm86`, expands `asm/syscalls_32.h` twice, exports `syscall_table_size`. Integration role: guest system-call dispatch core. Risks/study notes: any syscall list mismatch with register ABI or compat expectations breaks guest ABI.

## `sources/bpf-next/arch/x86/um/sys_call_table_64.c`
Purpose: builds the 64-bit UML syscall dispatch table. Important configuration: same pattern as 32-bit but only stubs hardware-only `iopl/ioperm`. Integration role: 64-bit guest syscall dispatch. Risks/study notes: table order is ABI.

## `sources/bpf-next/arch/x86/um/syscalls_32.c`
Purpose: 32-bit UML-specific syscall implementation stubbing `arch_prctl` as invalid. Integration role: fills a syscall slot expected by shared tables while documenting absence on i386 UML. Risks/study notes: intentionally returns `-EINVAL`, not `-ENOSYS`.

## `sources/bpf-next/arch/x86/um/syscalls_64.c`
Purpose: 64-bit UML-specific syscall implementations for `arch_prctl` and `mmap`, plus no-op `arch_switch_to()`. Important symbols: `arch_prctl()`, `SYSCALL_DEFINE2(arch_prctl)`, `SYSCALL_DEFINE6(mmap)`. Dependencies: FS/GS base stored in UML regs, `ksys_mmap_pgoff`, page alignment. Integration role: guest-visible arch syscalls and context-switch semantics for x86_64 UML. Risks/study notes: `arch_prctl()` currently manipulates `current` registers even when passed `task`, which is enough for visible code paths here but worth studying in ptrace contexts.

## `sources/bpf-next/arch/x86/um/sysrq_32.c`
Purpose: prints 32-bit UML register state for sysrq/debugging. Important symbol: `show_regs()`. Dependencies: ptrace register accessors, taint info, SMP CPU id. Integration role: diagnostic dump path. Risks/study notes: formatting is old-style and selective.

## `sources/bpf-next/arch/x86/um/sysrq_64.c`
Purpose: 64-bit UML register dump for debugging. Important symbol: `show_regs()`. Dependencies: module list, current task, utsname, ptrace accessors. Integration role: diagnostic visibility during faults/sysrq. Risks/study notes: prints symbolic RIP via `%pS`, so kallsyms availability affects usefulness.

## `sources/bpf-next/arch/x86/um/tls_32.c`
Purpose: full 32-bit UML TLS descriptor management, including host capability detection, deferred flushing, syscall handlers, and ptrace helpers. Important symbols: `host_supports_tls`, `host_gdt_entry_tls_min`, `do_set_thread_area()`, `load_TLS()`, `arch_switch_tls()`, `arch_set_tls()`, `SYSCALL_DEFINE1(set_thread_area)`, `SYSCALL_DEFINE1(get_thread_area)`, `ptrace_{get,set}_thread_area()`, `__setup_host_supports_tls()`. Dependencies: host TLS backend, seccomp stub shared data, `LDT_empty()`, thread arch TLS array. Integration role: emulates x86 TLS semantics on top of host thread areas for 32-bit UML guests. Risks/study notes: deferred syncing in seccomp mode is subtle; host GDT slot range is runtime-detected; kernel threads skip TLS switching.

## `sources/bpf-next/arch/x86/um/tls_64.c`
Purpose: minimal 64-bit TLS handling via FS base. Important symbols: `clear_flushed_tls()`, `arch_set_tls()`. Integration role: satisfies clone/settls semantics on x86_64 UML without descriptor juggling. Risks/study notes: GS base is not handled here; only `FS_BASE` is set from `CLONE_SETTLS`.

## `sources/bpf-next/arch/x86/um/user-offsets.c`
Purpose: generates host register and constant offsets used by shared UML host/userspace code. Important symbols: `DEFINE(HOST_*)`, `UM_FRAME_SIZE`, `UM_POLL*`, `UM_PROT_*`. Dependencies: host libc/kernel `struct user_regs_struct`, `linux/kbuild.h`, bitness. Integration role: source of `include/generated/user_constants.h`, which many `sysdep` headers depend on. Risks/study notes: generated values are host-ABI sensitive; 64-bit omits some segment registers under `#if 0`.

## `sources/bpf-next/arch/x86/um/vdso/Makefile`
Purpose: builds the UML x86_64 vDSO shared object and transport object. Important configuration: `vobjs-y`, `vdso.so/dbg`, custom `vdso.lds`, `CFL` for PIC/no stack protector/frame pointers, `quiet_cmd_vdso`. Dependencies: linker script, `vdso.S`, `um_vdso.c`, objcopy stripping. Integration role: produces userspace-callable vDSO image later embedded by `vdso.S`. Risks/study notes: comments emphasize debugging friendliness over max optimization; only x86_64 is visible in this subset.

## `sources/bpf-next/arch/x86/um/vdso/um_vdso.c`
Purpose: implements UML vDSO entrypoints by turning them into raw syscalls so UML can intercept them. Important symbols: `__vdso_clock_gettime`, `__vdso_gettimeofday`, `__vdso_time`, and weak aliases `clock_gettime`, `gettimeofday`, `time`. Dependencies: syscall numbers, x86_64 syscall ABI, userspace-safe headers. Integration role: tiny userspace helper mapped into guest processes. Risks/study notes: unlike native fast vDSOs, this is just a trap veneer; ABI exposure is via symbol names in linker script.

## `sources/bpf-next/arch/x86/um/vdso/vdso-layout.lds.S`
Purpose: shared linker layout for the UML vDSO shared object. Important sections: dynamic/linker metadata, note, eh_frame, rodata/data, altinstructions, aligned `.text`, explicit `PHDRS`. Dependencies: `VDSO_PRELINK` supplied by includer. Integration role: guarantees one RX PT_LOAD plus supporting headers in a predictable layout. Risks/study notes: section table and program headers are intentionally preserved/structured for tooling compatibility.

## `sources/bpf-next/arch/x86/um/vdso/vdso-note.S`
Purpose: emits ELF note data containing `LINUX_VERSION_CODE`. Integration role: fills the vDSO PT_NOTE referenced by tooling/debuggers. Risks/study notes: minimal metadata only.

## `sources/bpf-next/arch/x86/um/vdso/vdso.S`
Purpose: embeds the built `vdso.so` into kernel init data as `vdso_start`..`vdso_end`. Integration role: transport object copied into a page at boot by `vma.c`. Risks/study notes: build-path coupling is strict.

## `sources/bpf-next/arch/x86/um/vdso/vdso.lds.S`
Purpose: 64-bit UML vDSO linker script wrapper that sets prelink address and exported symbol versions. Important symbols/config: `VDSO_PRELINK`, versioned exports for `clock_gettime/gettimeofday/time` and `__vdso_*`, `VDSO64_PRELINK`. Integration role: controls userspace ABI of the UML vDSO. Risks/study notes: symbol export list is the ABI boundary; adding/removing names is user-visible.

## `sources/bpf-next/arch/x86/um/vdso/vma.c`
Purpose: initializes and maps the embedded UML vDSO into each process. Important symbols: `um_vdso_addr`, `um_vdso`, `init_vdso()`, `arch_setup_additional_pages()`, `vdso_mapping`. Dependencies: embedded `vdso_start/end`, task `task_size`, special mapping APIs. Integration role: runtime half of UML vDSO delivery. Risks/study notes: assumes vDSO fits in one page and installs it at `task_size - PAGE_SIZE`.

## `sources/bpf-next/arch/x86/video/Makefile`
Purpose: declares `video-common.o` for x86 video support build. Integration role: simple object list hook. Risks/study notes: no special flags or generated artifacts.

## `sources/bpf-next/arch/x86/video/video-common.c`
Purpose: common x86 video helpers for framebuffer page protections and primary-device detection. Important symbols: `pgprot_framebuffer()`, `video_is_primary_device()`. Dependencies: PCI, sysfb primary display info, VGA arbitration, cache-mode helpers. Integration role: shared runtime helpers used by x86 video drivers. Risks/study notes: `video_is_primary_device()` falls back from VGA default device to resource matching against boot screen info.

## `sources/bpf-next/arch/x86/virt/Makefile`
Purpose: selects virtualization support subdirectories and optional `hw.o` when KVM x86 is enabled. Integration role: build entrypoint for common VMX/SVM host-side virtualization management. Risks/study notes: KVM config is normalized with `subst m,y`.

## `sources/bpf-next/arch/x86/virt/hw.c`
Purpose: common x86 host-virtualization enable/disable framework used by KVM for VMX or SVM, including emergency shutdown on reboot/crash. Important symbols: `struct x86_virt_ops`, `virt_ops`, `virt_rebooting`, per-CPU `virtualization_nr_users`, emergency callback registration, VMX/SVM init/enable/disable paths, `x86_virt_get_ref()`, `x86_virt_put_ref()`, `x86_virt_emergency_disable_virtualization_cpu()`, `x86_virt_init()`. Dependencies: CR4/VMX MSRs, EFER/SVM, Intel PT handling, per-CPU VMCS allocation, RCU callback for KVM. Integration role: reference-counted hardware virtualization ownership layer under KVM. Risks/study notes: emergency disable paths are NMI/reboot sensitive; VMX/SVM mutual exclusivity is assumed; per-CPU state plus preemption guards enforce CPU-local enable symmetry.

## `sources/bpf-next/arch/x86/virt/svm/Makefile`
Purpose: selects AMD SVM/SEV sources based on config. Integration role: build hook for SNP/SEV support and command-line parsing. Risks/study notes: split between `CONFIG_KVM_AMD_SEV` and `CONFIG_CPU_SUP_AMD`.

## `sources/bpf-next/arch/x86/virt/svm/cmdline.c`
Purpose: parses `sev=` kernel command line options into `sev_cfg`. Important symbols: global `sev_cfg`, `init_sev_config()`, `__setup("sev=", ...)`. Dependencies: CPU feature checks, `cc_platform_clear()`, `setup_clear_cpu_cap()`. Integration role: early policy input for SEV/SNP host behavior. Risks/study notes: only `debug` and `nosnp` are recognized; `nosnp` is rejected under hypervisor contexts and otherwise clears both CPU cap and cc-platform attribute.

## `sources/bpf-next/arch/x86/virt/svm/sev.c`
Purpose: host-side AMD SEV-SNP infrastructure: RMP table discovery/mapping, E820 fixups, SNP enable/prepare/shutdown, RMP entry lookup/update, direct-map adjustment, and leaked-page tracking. Important symbols: `struct rmpentry`, `struct rmpentry_raw`, segmented/non-segmented RMP helpers, `snp_fixup_e820_tables()`, `snp_prepare()`, `snp_shutdown()`, `snp_rmptable_init()`, `snp_probe_rmptable_info()`, `snp_lookup_rmpentry()`, `psmash()`, `rmp_make_private/shared()`, `__snp_leak_pages()`, `kdump_sev_callback()`. Dependencies: MSRs, CPUID leaves, memblock/e820, memremap, IOMMU SNP enable, page-table lookup helpers, `cc_platform` state, firmware ABI return codes. Integration role: foundational host memory-ownership machinery for SNP/KVM. Risks/study notes: this is one of the most failure-sensitive files here; RMP sizing and segmentation math must exactly match firmware/CPU behavior, direct-map splitting avoids host crashes on mixed shared/private PFNs, and many paths assume early-boot or crash-context constraints.

## `sources/bpf-next/arch/x86/virt/vmx/Makefile`
Purpose: selects Intel TDX host support subtree when configured. Integration role: build hook only. Risks/study notes: no local logic.

## `sources/bpf-next/arch/x86/virt/vmx/tdx/Makefile`
Purpose: builds TDX host-side SEAMCALL support objects. Integration role: ties `seamcall.o` and `tdx.o` into the VMX/TDX subtree. Risks/study notes: only assembly transport visible in this subset.

## `sources/bpf-next/arch/x86/virt/vmx/tdx/seamcall.S`
Purpose: host-side assembly wrappers for invoking SEAM software (P-SEAMLDR / TDX module) with various register-save conventions. Important symbols: `__seamcall`, `__seamcall_ret`, `__seamcall_saved_ret`, `TDX_MODULE_CALL`. Dependencies: included `tdxcall.S` macro implementation, x86 calling convention, `.noinstr.text` for non-instrumentable path. Integration role: lowest-level TDX host ABI bridge used by higher-level TDX/KVM code. Risks/study notes: register contract is the interface; `__seamcall_saved_ret` lives in no-instrumentation text because KVM requires it for TD entry paths.
