## `sources/bpf-next/tools/perf/util/hwmon_pmu.h`
- Purpose: public interface for perf’s hwmon PMU support, describing how sysfs hwmon files are recognized and exposed as PMU events.
- Important symbols: `enum hwmon_type`, `enum hwmon_item`, and `union hwmon_pmu_event_key` encode `<type><num>_<item>` filenames; comments note test exposure and endian-safety concerns for the bitfield key.
- Dependencies: `pmu.h`, `struct perf_event_attr`, parse-events types, `struct perf_thread_map`, and list handling from the wider perf util layer.
- Integration role: declares constructors/destructors (`hwmon_pmu__new`, `hwmon_pmu__exit`), event iteration/configuration helpers, discovery (`perf_pmus__read_hwmon_pmus`), and `evsel` open/read hooks for hwmon-backed events.
- Risks: `union hwmon_pmu_event_key` relies on bitfields and packing assumptions; filename parsing must stay aligned with kernel hwmon sysfs naming rules; API surface is broad but implementation is elsewhere.
- Study notes: start from `parse_hwmon_filename()` and `hwmon_pmu__config_terms()` when tracing how user event syntax becomes PMU config.

## `sources/bpf-next/tools/perf/util/include/asm/asm-offsets.h`
- Purpose: empty stub header for tools/perf builds.
- Important symbols/configuration: none; only SPDX and `/* stub */`.
- Dependencies: none directly.
- Integration role: satisfies includes from copied kernel/userspace-shared sources that expect `asm/asm-offsets.h`.
- Risks: if imported assembly starts depending on real offset constants, this stub becomes insufficient.
- Study notes: treat as build glue, not behavior.

## `sources/bpf-next/tools/perf/util/include/asm/cpufeature.h`
- Purpose: minimal x86 feature stub for tools/perf assembly reuse.
- Important symbols: `X86_FEATURE_REP_GOOD` defined as `0`.
- Dependencies: none beyond preprocessor inclusion.
- Integration role: explicitly documented as enabling inclusion of `arch/x86/lib/memcpy_64.S`.
- Risks: only one feature bit exists here; any new assembly dependency on richer `cpufeature.h` semantics will break or silently miscompile.
- Study notes: this is compatibility scaffolding, not actual CPU feature detection.

## `sources/bpf-next/tools/perf/util/include/asm/dwarf2.h`
- Purpose: dummy DWARF CFI macro header for assembly sources reused in tools/perf.
- Important symbols: `CFI_STARTPROC`, `CFI_ENDPROC`, `CFI_REMEMBER_STATE`, `CFI_RESTORE_STATE` all expand to nothing.
- Dependencies: none.
- Integration role: lets userspace build x86 assembly files without kernel DWARF annotation machinery.
- Risks: drops unwind annotations entirely; acceptable for buildability, but unsuitable if tools-side unwinding ever expects these assembler CFI records.
- Study notes: another portability shim.

## `sources/bpf-next/tools/perf/util/include/asm/swab.h`
- Purpose: empty stub for `asm/swab.h`.
- Important symbols/configuration: none.
- Dependencies: none.
- Integration role: header-presence compatibility only.
- Risks: any future caller expecting byte-swap helpers from this path will fail at compile time.
- Study notes: no logic here.

## `sources/bpf-next/tools/perf/util/include/asm/system.h`
- Purpose: empty compatibility header.
- Important symbols/configuration: none.
- Dependencies: none.
- Integration role: satisfies kernel-style includes in tools/perf.
- Risks: same as other stubs; safe only while no symbols are needed.
- Study notes: purely structural.

## `sources/bpf-next/tools/perf/util/include/asm/uaccess.h`
- Purpose: tools-side stub for kernel user-access helpers.
- Important symbols: `__get_user`, `get_user`, and `access_ok`; `__get_user` simply dereferences `dest` into `src` and returns `0`, `access_ok` is always `1`.
- Dependencies: none.
- Integration role: enables code shared from kernel contexts to compile in userspace without fault-handling machinery.
- Risks: semantics are intentionally fake; any caller relying on fault safety, address validation, or exact kernel behavior would be wrong in tools/perf.
- Study notes: treat as “trusted memory copy” macro veneer.

## `sources/bpf-next/tools/perf/util/include/dwarf-regs.h`
- Purpose: central DWARF register mapping API for perf annotation/unwind features across architectures.
- Important symbols: fallback ELF machine constants, `EM_HOST`/`EF_HOST` selection by host compiler target, sentinel pseudo-registers `DWARF_REG_PC` and `DWARF_REG_FB`, and a large set of mapping helpers guarded by `HAVE_LIBDW_SUPPORT`.
- Dependencies: `annotate.h`, `<elf.h>`, libdw-enabled builds, and architecture-specific register-number conventions.
- Integration role: abstracts conversions between perf register numbers, textual register names, ELF machine IDs, and DWARF register numbers; also exposes `get_powerpc_regs()` for instruction annotation support.
- Risks: host-architecture detection is compile-time only; unsupported or newly added architectures fall back to `EM_NONE`; non-libdw builds silently return `-1`/no-op for some helpers.
- Study notes: the API boundary is here, but architecture-specific mapping tables live elsewhere; the `flags` parameter matters for ABI-sensitive targets like CSKY.

## `sources/bpf-next/tools/perf/util/include/linux/linkage.h`
- Purpose: tools/perf copy of kernel-style assembly symbol/linkage macros.
- Important symbols: `ASM_NL`, `__ALIGN`, `SYM_ENTRY`, `SYM_START`, `SYM_END`, `SYM_ALIAS`, `SYM_FUNC_START/END`, and typed/PIC alias helpers.
- Dependencies: assembler syntax, ELF symbol type constants like `STT_FUNC`.
- Integration role: provides a consistent macro layer so kernel-derived assembly can assemble in tools/perf with symbol visibility/alignment metadata.
- Risks: macro behavior is simplified versus kernel variants, especially around CFI/typed symbols; assembler portability depends on these defaults being accepted by the toolchain.
- Study notes: relevant when tracing why imported assembly compiles outside the kernel tree.

## `sources/bpf-next/tools/perf/util/intel-bts.c`
- Purpose: perf auxtrace consumer for Intel BTS branch trace data, converting raw BTS buffers into synthesized perf samples and error events.
- Important symbols: `struct intel_bts`, `struct intel_bts_queue`, `struct branch`; core hooks include `intel_bts_process_event`, `intel_bts_process_auxtrace_event`, `intel_bts_flush`, `intel_bts_process_auxtrace_info`; synthesis path uses `intel_bts_synth_branch_sample()`.
- Dependencies: perf auxtrace/session/event infrastructure, thread and machine memory lookup, `intel_pt_get_insn()` from the PT instruction decoder, TSC conversion, and synthetic event helpers.
- Integration role: wires BTS into `session->auxtrace`, manages per-queue buffers and heap ordering, repairs snapshot overlap, decodes branch direction/type, optionally feeds thread-stack state, and emits synthesized `branches` samples.
- Risks: assumes fixed `struct branch` layout and little-endian BTS records; snapshot overlap handling is simplistic byte matching on branch-sized boundaries; split buffers are explicitly unsupported; instruction fetch failures can degrade branch classification.
- Study notes: follow `intel_bts_process_queue()` for runtime flow, and `intel_bts_process_auxtrace_info()` for initialization/config propagation from AUXTRACE_INFO.

## `sources/bpf-next/tools/perf/util/intel-bts.h`
- Purpose: public declarations/constants for Intel BTS recording and decoding support.
- Important symbols: `INTEL_BTS_PMU_NAME`, AUXTRACE_INFO private-field indices (`INTEL_BTS_PMU_TYPE` through `INTEL_BTS_SNAPSHOT_MODE`), and `INTEL_BTS_AUXTRACE_PRIV_SIZE`.
- Dependencies: `u64`, perf session/event forward declarations, auxtrace recording layer.
- Integration role: shared contract between BTS producer/consumer sides for the auxtrace private metadata layout.
- Risks: enum order is ABI-like for the auxtrace private array; changes require synchronized producer/consumer updates.
- Study notes: keep this in sync with `intel_bts_process_auxtrace_info()` field extraction.

## `sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-decoder.c`
- Purpose: full Intel PT stream decoder and state machine, transforming PT packets and instruction walks into higher-level trace samples, timestamps, events, and synchronization state.
- Important symbols: `struct intel_pt_decoder` is the core mutable engine; major entry points are `intel_pt_decoder_new()`, `intel_pt_decode()`, `intel_pt_fast_forward()`, and `intel_pt_find_overlap()`. Internal subsystems cover packet walking, instruction walking, timestamp correlation (`TSC`/`TMA`/`MTC`/`CYC`/`CBR`), VM time correlation, PSB sync/resync, hop/leap fast modes, return stack handling, and overlap detection.
- Dependencies: packet decoder, instruction decoder, auxtrace buffer callbacks, VMCS lookup callback, logging, Linux helpers, and caller-supplied trace/instruction accessors in `intel_pt_params`.
- Integration role: this is the central PT decoding engine used by higher perf PT features; it abstracts raw packet parsing into `struct intel_pt_state` samples, including flags for branches, transactions, PTWRITE, power events, block items, CFE/EVD payloads, and sampled IPC/cycle information.
- Risks: very stateful and error-prone code path with many recovery states; timestamp logic is subtle and architecture-specific; VM time-correlation can rewrite trace bytes in-place; overlap heuristics depend on PSB/TSC presence and may mis-handle unusual traces; infinite-loop detection is heuristic.
- Study notes: read in layers: constructor/setup, sync (`intel_pt_sync*`), steady-state decode (`intel_pt_walk_trace`), timestamp subsystem, then overlap/fast-forward helpers. `pkt_state` transitions define most behavior.

## `sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-decoder.h`
- Purpose: public API and data-model header for the Intel PT decoder.
- Important symbols: sample flags (`INTEL_PT_IN_TX`, `INTEL_PT_SAMPLE_IPC`, etc.), `enum intel_pt_sample_type`, period/error enums, block-type metadata, `struct intel_pt_blk_items`, `struct intel_pt_vmcs_info`, `struct intel_pt_evd`, `struct intel_pt_state`, `struct intel_pt_buffer`, and `struct intel_pt_params`.
- Dependencies: `rbtree.h`, instruction decoder types, fixed-width integers.
- Integration role: defines the callback contract the embedding layer must implement (`get_trace`, `walk_insn`, `lookahead`, `findnew_vmcs_info`) and the state record returned by `intel_pt_decode()`.
- Risks: layout is large and semantically dense; some fields are dual-use or only meaningful under certain packet types; bitmask-driven block-item representation is compact but easy to misuse.
- Study notes: this header is the best map of decoder outputs; study `intel_pt_state` before reading the `.c` file.

## `sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-insn-decoder.c`
- Purpose: x86 instruction-classifier for Intel PT, built on the kernel `insn` decoder.
- Important symbols: `intel_pt_insn_decoder()` classifies decoded instructions into `intel_pt_insn_op` and `intel_pt_insn_branch`; exported helpers are `intel_pt_get_insn()`, `arch_is_uncond_branch()`, `dump_insn()`, `intel_pt_insn_name()`, `intel_pt_insn_desc()`, and `intel_pt_insn_type()`.
- Dependencies: `arch/x86/include/asm/insn.h`, perf event/sample headers, endian handling for relative immediates.
- Integration role: supplies the PT decoder and BTS synthesizer with branch semantics, relative targets, instruction bytes, and mapping to `PERF_IP_FLAG_*`.
- Risks: x86-specific; classification covers important branch/system opcodes but deliberately treats many instructions as `OTHER`; correctness depends on kernel `insn_decode()` and special handling like `jmpabs`/REX2.
- Study notes: `intel_pt_insn_type()` is the bridge from decoded opcodes to perf branch flags; `emulated_ptwrite` exists in the struct but this file only initializes it false.

## `sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-insn-decoder.h`
- Purpose: public type/function declarations for the PT instruction decoder.
- Important symbols: `INTEL_PT_INSN_DESC_MAX`, `INTEL_PT_INSN_BUF_SZ`, enums for instruction op and branch kind, and `struct intel_pt_insn`.
- Dependencies: standard integer types.
- Integration role: shared contract between low-level instruction decoding, the PT decoder, logging, and BTS synthesis.
- Risks: header uses `bool` in `struct intel_pt_insn` but does not include `<stdbool.h>` directly, so correctness depends on transitive inclusion order.
- Study notes: compact header, but critical because `INTEL_PT_INSN_BUF_SZ` constrains several copy/logging paths.

## `sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-log.c`
- Purpose: optional debug logging backend for PT decoding, including packet/instruction dumps and on-error ring-buffered capture.
- Important symbols: global logging state (`intel_pt_enable_logging`), `struct log_buf`, and APIs `intel_pt_log_enable/disable`, `intel_pt_log_set_name`, `intel_pt_log_dump_buf`, plus internal `__intel_pt_log_*` emitters.
- Dependencies: stdio, `fopencookie`, Linux helpers, packet/instruction description helpers.
- Integration role: used by decoder macros to emit human-readable PT trace/debug output either directly or into a bounded circular buffer that can be dumped later.
- Risks: global mutable state is process-wide and not thread-safe; `strncpy` + `strcat` truncation logic is simple; ring-buffer dump intentionally drops partial first line after wrap.
- Study notes: the cookie-backed buffer is the nontrivial part; useful when studying decoder diagnostics.

## `sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-log.h`
- Purpose: logging interface and convenience macros for PT decoder components.
- Important symbols: `intel_pt_log*` macro family, `x64_fmt`, `intel_pt_enable_logging`, and small inline wrappers `intel_pt_log_at()` / `intel_pt_log_to()`.
- Dependencies: compiler `__printf` annotation, fixed-width formatting support.
- Integration role: keeps logging callsites cheap when disabled and routes formatting through `intel_pt_log.c`.
- Risks: macro-based API assumes arguments are side-effect-safe; enabled logging still uses global backend state.
- Study notes: grep these macros in decoder code to find major debug checkpoints.

## `sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-pkt-decoder.c`
- Purpose: raw Intel PT packet parser and pretty-printer.
- Important symbols: `intel_pt_get_packet()`, `intel_pt_upd_pkt_ctx()`, `intel_pt_pkt_desc()`, and many packet-specific helpers (`intel_pt_get_tma`, `intel_pt_get_ip`, `intel_pt_get_ext`, etc.); `packet_name[]` maps enum values to strings.
- Dependencies: endian/unaligned helpers, packet definitions in the header.
- Integration role: converts byte streams into `struct intel_pt_pkt` records, including context-sensitive BIP decoding inside block packets and normalization of packet descriptions for logs.
- Risks: parser correctness is critical because the higher decoder trusts `type/count/payload`; `intel_pt_get_packet()` skips trailing zero padding up to 8 bytes, which is subtle but intentional; ext opcode handling must stay aligned with Intel PT packet encoding.
- Study notes: start with `intel_pt_do_get_packet()` dispatch logic, then `intel_pt_upd_pkt_ctx()` to understand why block-item context is threaded through callers.

## `sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-pkt-decoder.h`
- Purpose: packet decoder interface and Intel PT packet-format constants.
- Important symbols: `INTEL_PT_NEED_MORE_BYTES`, `INTEL_PT_BAD_PACKET`, `INTEL_PT_PSB_STR`, `INTEL_PT_PSB_LEN`, `INTEL_PT_PKT_MAX_SZ`, `INTEL_PT_VMX_NR_FLAG`, `enum intel_pt_pkt_type`, `struct intel_pt_pkt`, and `enum intel_pt_pkt_ctx`.
- Dependencies: standard integer types.
- Integration role: shared wire-format contract for packet parsing, higher-level decode logic, and logging.
- Risks: enum values and PSB constants are protocol-defining; callers must preserve `pkt_ctx` across packets for correct BIP decoding.
- Study notes: this header is the compact reference for PT packet taxonomy before diving into the parser or full decoder.
