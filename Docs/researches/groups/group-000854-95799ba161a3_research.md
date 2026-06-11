## `sources/bpf-next/arch/powerpc/sysdev/xive/common.c`
- Purpose: core PowerPC XIVE host driver logic shared by backends. It owns IRQ-domain registration, per-CPU queue scanning, generic IRQ chip callbacks, CPU bringup/teardown, SMP IPI plumbing, debugfs/xmon reporting, and command-line toggles.
- Important symbols/config: global state `__xive_enabled`, `xive_cmdline_disabled`, `xive_tima`, `xive_tima_offset`, `xive_irq_priority`, `xive_store_eoi`, backend vtable `xive_ops`, IRQ domain `xive_irq_domain`, per-CPU `struct xive_cpu *xive_cpu`. The queue reader/scanner pair `xive_read_eq()` and `xive_scan_interrupts()` are the hot path.
- Dependencies: Linux IRQ core (`irq_domain`, `irq_chip`, `irq_desc`), PowerPC TIMA MMIO (`out_8`, `in_be64`), backend hooks from `struct xive_ops`, SMP/IPI helpers, debugfs/xmon. `xive_irq_data`/`xive_q` definitions come from included XIVE headers, not this file.
- Integration role: backends only provide hardware-specific operations; this file translates them into Linux IRQ behavior. `xive_core_init()` wires `ppc_md.get_irq`, creates the domain, prepares the boot CPU, and enables interrupt flow. `xive_irq_chip` is the generic chip for mapped sources; `xive_ipi_chip` is a separate per-CPU IPI chip.
- Risks: queue/accounting logic is race-sensitive. `saved_p`, `stale_p`, `count`, and `pending_count` coordinate source masking with queue occupancy; bugs here can lose interrupts or overfill queues. Hotplug paths (`xive_flush_cpu_queue()`) depend on retrigger/EOI behavior being correct for both MSIs and LSIs. `xive_irq_domain_alloc()` appears to call `irq_clear_status_flags(virq, IRQ_LEVEL)` inside a loop without `+ i`, which is worth checking.
- Study notes: trace `xive_get_irq()` -> `xive_ops->update_pending()` -> `xive_scan_interrupts()` first. Then study source-state transitions around `xive_do_source_set_mask()`, `xive_irq_eoi()`, and `xive_irq_set_vcpu_affinity()`; those functions explain most of the driver’s correctness model.

## `sources/bpf-next/arch/powerpc/sysdev/xive/native.c`
- Purpose: OPAL/powernv backend for the generic XIVE core. It maps IRQ ESB pages, configures sources/queues/VPs through OPAL calls, manages provisioning pages, and sets up pool virtual processors for KVM-related use.
- Important symbols/config: `xive_native_ops`, `xive_queue_shift`, `xive_pool_vps`, provisioning state (`xive_provision_size`, `xive_provision_chips`, `xive_provision_cache`), capability booleans `xive_has_single_esc` and `xive_has_save_restore`. Exported helpers include queue/VP state APIs used outside this file.
- Dependencies: OPAL interfaces such as `opal_xive_get_irq_info`, `opal_xive_set_irq_config`, `opal_xive_set_queue_info`, `opal_xive_alloc_vp_block`, `opal_xive_reset`; OF properties for queue sizes and provisioning; KVM hook `kvmppc_set_xive_tima()`.
- Integration role: fills `struct xive_ops` for `xive_core_init()`. `xive_native_init()` discovers the OPAL XIVE node, maps TIMA windows, switches firmware into exploitation mode, allocates pool VPs, and then hands control to the common layer. `xive_native_update_pending()` is the backend’s ACK implementation.
- Risks: most OPAL calls spin on `OPAL_BUSY`; a firmware issue can stall bringup/teardown. `xive_native_populate_irq_data()` maps EOI first and can leak it if trigger-page mapping fails. Provisioning is lazy and depends on firmware returning `OPAL_XIVE_PROVISIONING`; mis-sized provisioning cache/pages would fail only at runtime.
- Study notes: read `xive_native_init()` as the backend entry point, then `xive_native_configure_queue()` and `xive_native_update_pending()` to understand queue semantics and TIMA interaction. The exported VP/queue state helpers are KVM-facing surface area.

## `sources/bpf-next/arch/powerpc/sysdev/xive/spapr.c`
- Purpose: sPAPR/pseries backend for the XIVE core. It performs the same conceptual work as `native.c`, but via PAPR hypercalls and guest-visible DT properties rather than OPAL native interfaces.
- Important symbols/config: `xive_spapr_ops`, `xive_queue_shift`, IRQ allocator state `struct xive_irq_bitmap` plus global list `xive_irq_bitmaps`. Hypercall wrappers `plpar_int_*()` centralize retry-on-busy behavior.
- Dependencies: PAPR hcalls (`H_INT_*`), device tree properties `ibm,xive-lisn-ranges`, `ibm,xive-eq-sizes`, `/ibm,plat-res-int-priorities`, architecture vector 5 parsing, secure guest helpers `uv_share_page()` / `uv_unshare_page()`.
- Integration role: `xive_spapr_init()` discovers `"ibm,power-ivpe"`, maps the OS TIMA ring, builds the logical interrupt allocator from DT-provided LISN ranges, chooses a usable priority not reserved by the hypervisor, and then delegates to `xive_core_init()`. It also provides ESB access via hypercall when pages are not directly mappable.
- Risks: IRQ allocation is manually bitmap-based; incorrect DT ranges or freeing the wrong LISN can corrupt allocation state. Queue setup/shutdown must mirror secure-guest page sharing exactly. `xive_spapr_match()` always returns true, so cascaded-controller filtering is explicitly deferred.
- Study notes: start with the hcall wrappers, then `xive_spapr_populate_irq_data()` for source capabilities and `xive_spapr_update_pending()` for the OS-ring ACK path. The `xive_spapr_disabled()` logic is also important because it overrides `xive=off` when the hypervisor only supports exploit mode.

## `sources/bpf-next/arch/powerpc/sysdev/xive/xive-internal.h`
- Purpose: private interface between the common XIVE core and backend implementations.
- Important symbols/config: sentinel IRQ values `XIVE_BAD_IRQ`/`XIVE_MAX_IRQ`, per-CPU state `struct xive_cpu`, backend vtable `struct xive_ops`, helper `xive_alloc_order()`, and externs for `xive_cmdline_disabled` and `xive_has_save_restore`.
- Dependencies: visible dependence on `struct xive_irq_data`, `struct xive_q`, OF nodes, seq_file/debugfs types, and SMP-only IPI hooks from public PowerPC XIVE headers.
- Integration role: defines the contract backends must satisfy. The common code calls function pointers here for IRQ population/configuration, queue setup, CPU lifecycle, pending-update, ESB access, and optional SMP/debug support.
- Risks: several callbacks are optional in practice (`prepare_cpu`, `sync_source`, debug hooks), so callers rely on NULL checks rather than type-level guarantees. Backend authors must preserve subtle semantics around queue initialization and source synchronization.
- Study notes: this header is the best map of subsystem layering. Read it before `common.c`, then compare `xive_native_ops` and `xive_spapr_ops` against it.

## `sources/bpf-next/arch/powerpc/tools/Makefile`
- Purpose: build rule for generating `vmlinux.arch.S`, which holds ftrace out-of-line stub metadata/space for powerpc.
- Important symbols/config: custom command `gen_ftrace_ool_stubs`, script input `ftrace-gen-ool-stubs.sh`, config inputs `CONFIG_PPC_FTRACE_OUT_OF_LINE_NUM_RESERVE`, `CONFIG_64BIT`, and tool `$(OBJDUMP)`.
- Dependencies: Kbuild `if_changed`, `vmlinux.o`, and the shell script in the same directory.
- Integration role: runs late enough to inspect relocations in `vmlinux.o` and emit an assembly file consumed by the final link.
- Risks: correctness depends on `objdump` output format and on the reserve count config matching kernel text growth.
- Study notes: pair this file with `ftrace-gen-ool-stubs.sh`; the Makefile is just the plumbing.

## `sources/bpf-next/arch/powerpc/tools/check-fpatchable-function-entry.sh`
- Purpose: compiler capability probe for `-fpatchable-function-entry` on ppc64 ELFv2.
- Important symbols/config: hard-codes `-m64 -mabi=elfv2`, tests both for section emission (`__patchable_function_entries`) and for two NOPs after the local entry point.
- Dependencies: shell pipeline using the provided compiler command, `grep`, and `awk`.
- Integration role: likely used by Kconfig/Kbuild feature detection to decide whether function-entry patching support is usable.
- Risks: tightly coupled to assembler text shape; compiler output format changes can break detection without the feature actually being broken.
- Study notes: the second probe is more specific than simple flag existence; it validates the exact codegen contract the arch relies on.

## `sources/bpf-next/arch/powerpc/tools/checkpatch.sh`
- Purpose: powerpc-specific wrapper around the kernel’s `scripts/checkpatch.pl`.
- Important symbols/config: computes `script_base` and forwards arguments while enabling `--subjective`, `--show-types`, and suppressing a curated ignore list.
- Dependencies: `realpath`, `dirname`, and the top-level kernel `scripts/checkpatch.pl`.
- Integration role: standardizes local style checking for this architecture tree with fewer false positives on known acceptable patterns.
- Risks: if the upstream script path moves, the wrapper breaks. Ignored checks can also hide real issues if conventions evolve.
- Study notes: the ignore list documents recurring architecture-specific deviations from generic checkpatch expectations.

## `sources/bpf-next/arch/powerpc/tools/ftrace-gen-ool-stubs.sh`
- Purpose: inspects `vmlinux.o` relocations in `__patchable_function_entries` and emits assembly reserving out-of-line ftrace trampolines for built-in text and init text.
- Important symbols/config: relocation kind switches between `R_PPC64_ADDR64` and `R_PPC_ADDR32`; computes `num_ool_stubs_total`, `num_ool_stubs_inittext`, `num_ool_stubs_text`, and `num_ool_stubs_text_end`.
- Dependencies: `objdump`, shell arithmetic, and Kbuild-generated inputs. Output assembly defines `ftrace_ool_stub_text_end[_count]` and `ftrace_ool_stub_inittext[_count]`.
- Integration role: bridges compile-time patchable-function metadata into concrete reserved trampoline space used by runtime ftrace.
- Risks: relies on exact section and relocation naming from the toolchain; miscounting would under- or over-reserve stub space.
- Study notes: the split between built-in text and init text matters because built-in text gets a configurable reserve while init text always gets exact space.

## `sources/bpf-next/arch/powerpc/tools/ftrace_check.sh`
- Purpose: post-link sanity check that `ftrace_caller` and `ftrace_tramp_text` stay within PowerPC branch reach limits.
- Important symbols/config: extracts `_stext`, `ftrace_caller`, and `ftrace_tramp_text` via `nm`, computes offsets with `bc`, then enforces `< 32MiB` and `< 64MiB` constraints.
- Dependencies: supplied `nm`, target `vmlinux`, `grep`, `cut`, `tr`, `bc`.
- Integration role: build-time guard against kernel text layout breaking direct or trampoline-assisted ftrace calls.
- Risks: assumes symbol names and section placement are stable. Failing the check pushes users toward disabling tracing or shrinking text, but does not auto-remediate.
- Study notes: useful when studying PowerPC branch-distance constraints for tracing codegen.

## `sources/bpf-next/arch/powerpc/tools/gcc-check-mprofile-kernel.sh`
- Purpose: compiler feature probe for `-mprofile-kernel` and the interaction with `notrace`.
- Important symbols/config: forces `-m64 -mabi=elfv2`, tests that `_mcount` is emitted for normal code and suppressed for `notrace` code.
- Dependencies: provided compiler command plus `grep`.
- Integration role: validates that the architecture can rely on GCC’s profiling mode for tracing/instrumentation.
- Risks: like the other probe scripts, this is brittle against textual assembly changes.
- Study notes: the negative test for `notrace` is the key contract check.

## `sources/bpf-next/arch/powerpc/tools/head_check.sh`
- Purpose: verifies that fixed-location 64-bit head code has not been shifted by linker-inserted branch stubs.
- Important symbols/config: checks `_stext`, `start_first_256B`, `text_start`, and `start_text` from `nm` output stored in a temp file.
- Dependencies: supplied `nm`, target `vmlinux`, shell text processing.
- Integration role: protects fragile early boot / exception entry layout assumptions described in the extensive header comment.
- Risks: it uses a fixed temp filename `.tmp_symbols.txt`, so parallel invocation could conflict. The check is only as good as the expected symbol conventions.
- Study notes: the comment block is substantive subsystem documentation; it explains why linker stubs are toxic before `r2`/TOC setup.

## `sources/bpf-next/arch/powerpc/tools/relocs_check.sh`
- Purpose: wraps the generic kernel relocation checker and filters out relocation types that are acceptable on PowerPC.
- Important symbols/config: passes through to `${srctree}/scripts/relocs_check.sh`, then excludes a whitelist including `R_PPC64_RELATIVE`, `R_PPC64_UADDR64`, `R_PPC_ADDR16_*`, and `R_PPC_NONE`.
- Dependencies: top-level script, shell, `grep`, `wc`.
- Integration role: architecture-specific post-processing so build logs only warn on suspicious relocations.
- Risks: whitelist maintenance is manual; newly acceptable relocation types would show as warnings until added.
- Study notes: this file is short but encodes ABI/toolchain expectations about which relocations may legitimately survive in `vmlinux`.

## `sources/bpf-next/arch/powerpc/tools/unrel_branch_check.sh`
- Purpose: scans early unrelocated kernel code for suspicious relative branches that target relocated code outside the interrupt/head region.
- Important symbols/config: uses `__end_interrupts` as stop address and explicitly exempts `__start_initialization_multiplatform`. Parses objdump disassembly and normalizes GNU/Clang branch syntax differences.
- Dependencies: supplied `objdump`, `nm`, `vmlinux`, shell arithmetic, `sed`.
- Integration role: another build-time guard for fragile early-boot code layout, complementary to `head_check.sh`.
- Risks: output parsing is complex and format-sensitive. The branch decoding logic handles multiple syntaxes manually and could misclassify future objdump changes.
- Study notes: this script doubles as documentation of which early branches are intentionally allowed and which are considered dangerous.

## `sources/bpf-next/arch/powerpc/xmon/Makefile`
- Purpose: build settings for the PowerPC xmon monitor.
- Important symbols/config: disables GCOV/KCOV/UBSAN/KASAN/KCSAN, removes ftrace flags for the whole directory, adds a Clang-specific frame-size warning override, and conditionally builds disassembly support with `CONFIG_XMON_DISASSEMBLY`.
- Dependencies: Kbuild variables and config symbols.
- Integration role: isolates xmon from instrumentation/sanitizers that would distort or destabilize low-level debug monitor code.
- Risks: broad sanitizer/tracing disablement reduces automated coverage; xmon correctness relies more on manual review/testing.
- Study notes: the Makefile explains why xmon sources are built unusually conservatively.

## `sources/bpf-next/arch/powerpc/xmon/ansidecl.h`
- Purpose: compatibility macro header imported from GNU/binutils-style code to abstract ANSI vs traditional C function prototypes and keywords.
- Important symbols/config: macros like `PTR`, `LONG_DOUBLE`, `DEFUN`, `PARAMS`, `EXFUN`, `DOTS`, with two branches depending on `__STDC__`/platform defines.
- Dependencies: none beyond the preprocessor.
- Integration role: supports legacy disassembler code in `ppc-dis.c` and related imported sources without rewriting their function declaration style.
- Risks: legacy macro style is easy to misuse and obscures prototypes for modern readers; fortunately it is localized to xmon disassembly code.
- Study notes: mostly historical baggage. Treat it as an adapter for imported binutils code.

## `sources/bpf-next/arch/powerpc/xmon/dis-asm.h`
- Purpose: minimal disassembly interface used by xmon.
- Important symbols/config: declares `print_address()`, and either real `print_insn_powerpc()` / `print_insn_spu()` or fallback inline hex printers when `CONFIG_XMON_DISASSEMBLY` is disabled.
- Dependencies: `printf` macro from `nonstdio.h` in callers; config symbol `CONFIG_XMON_DISASSEMBLY`.
- Integration role: lets xmon compile with or without bundled disassembler tables.
- Risks: fallback mode loses symbolic disassembly and only prints raw instruction words.
- Study notes: the inline fallbacks show that disassembly support is optional, not foundational, to xmon.

## `sources/bpf-next/arch/powerpc/xmon/nonstdio.c`
- Purpose: tiny stdio-like layer for xmon built on `udbg` console hooks, with optional pagination and line-buffered input editing.
- Important symbols/config: pagination state (`paginating`, `paginate_skipping`, `paginate_lpp`, `paginate_pos`), line buffer `line[256]`, core helpers `xmon_write()`, `xmon_getchar()`, `xmon_printf()`.
- Dependencies: `udbg_getc`, `udbg_write`, `vsnprintf`, `pr_cont`. Input editing understands backspace and Ctrl-U.
- Integration role: provides the console I/O substrate for xmon’s debugger-style UI and for the disassembler’s `printf` calls.
- Risks: static global state makes it non-reentrant. The fallback to `pr_cont()` is marked “dangerous”; if `udbg` hooks are absent, output semantics may be weak in crash/debug contexts.
- Study notes: `xmon_write()` is the main behavior point; pagination occurs only when enabled and only on newline boundaries.

## `sources/bpf-next/arch/powerpc/xmon/nonstdio.h`
- Purpose: public declarations/macros for the xmon stdio shim.
- Important symbols/config: exports pagination controls, `xmon_putchar`, `xmon_puts`, `xmon_gets`, and `xmon_printf`; aliases `printf` and `putchar` to xmon versions.
- Dependencies: `__printf` function attribute from kernel headers included by consumers.
- Integration role: allows imported code such as the disassembler to use familiar stdio names without libc.
- Risks: macro-redefining `printf`/`putchar` can surprise readers and makes include order matter.
- Study notes: this header is intentionally small; most behavior lives in `nonstdio.c`.

## `sources/bpf-next/arch/powerpc/xmon/ppc-dis.c`
- Purpose: xmon’s bundled PowerPC instruction disassembler, derived from GNU binutils, adapted to print via xmon I/O.
- Important symbols/config: opcode lookup path `lookup_powerpc()`, operand extraction `operand_value_powerpc()`, optional operand suppression `skip_optional_operands()`, and exported `print_insn_powerpc()`. Dialect bits are built from runtime CPU features (`TM`, Altivec, VSX) and `CONFIG_PPC64`.
- Dependencies: opcode/operand tables from `ppc.h`, CPU feature checks, `print_address()`, and xmon `printf`.
- Integration role: gives xmon symbolic instruction decoding when `CONFIG_XMON_DISASSEMBLY` is enabled; otherwise callers fall back to the stubs in `dis-asm.h`.
- Risks: imported decoder logic is table-driven and subtle; correctness depends heavily on external opcode metadata not shown here. The `insn_is_short` path exists but is never set in this file fragment, so short-instruction support may depend on omitted table/logic elsewhere or may be vestigial.
- Study notes: for reading flow, follow `print_insn_powerpc()` -> `lookup_powerpc()` -> operand-print switch. The code is mostly generic binutils logic wrapped for kernel use.
