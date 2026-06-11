## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-loongarch.c`
- Purpose/integration: LoongArch `perf annotate` arch plug-in; registers mnemonic-specific operand handlers so disassembly lines can be classified as calls, returns, or jumps and linked to symbols.
- Important symbols/deps: `loongarch_call__parse()` parses `#addr <name>` comments into `ops->target`; `loongarch_jump__parse()` resolves branch targets and computes in-function offsets; depends on `disasm.h`, `map.h`, `maps.h`, `symbol.h`, `thread.h`, and shared helpers like `call__scnprintf`, `ret_ops`, `arch__associate_ins_ops`.
- Risks/study notes: parser assumes objdump formatting very tightly; `name = strchr(endptr, '<'); name++;` has no null check, and `if (c++ == NULL)` is fragile pointer handling; mnemonic mapping is heuristic (`bl` call, `jirl` return, selected `b*` ops jump).

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-mips.c`
- Purpose/integration: Minimal MIPS classifier that maps branch/jump mnemonics to generic perf instruction ops for annotation rendering and control-flow handling.
- Important symbols/deps: `mips__associate_ins_ops()` uses prefix checks to select `call_ops`, `ret_ops`, or `jump_ops`; `arch__new_mips()` sets `arch->name`, ELF id, comment char `#`, and callback; only direct dependency here is `disasm.h` plus allocator/helpers.
- Risks/study notes: purely mnemonic-prefix driven, so correctness depends on objdump naming conventions; broad `name[0] == 'j' || name[0] == 'b'` fallback may over-classify uncommon instructions.

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-powerpc.c`
- Purpose/integration: PowerPC-specific annotation support does two jobs: classify branch/call/return mnemonics and identify arithmetic/load-store instructions from raw encodings for data-flow/type tracking.
- Important symbols/deps: `arithmetic_ops` and `load_store_ops` set `mem_ref`/`multi_regs`; `check_ppc_insn()` inspects `dl->raw.raw_insn` via `PPC_OP/PPC_21_30/PPC_22_30` and `bsearch()` tables; `update_insn_state_powerpc()` propagates register types for `mr`/OR-form moves when `HAVE_LIBDW_SUPPORT`; depends on `annotate-data.h`, `debug.h`, `disasm.h`.
- Risks/study notes: visible bug risk in `arithmetic__parse()` because `opcode = PPC_OP(...)` yields the major opcode, yet later compares that variable against XO-form constants like `234/232/202/200`; conditional-basic behavior is table-driven and only as good as those sorted opcode tables.

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-riscv64.c`
- Purpose/integration: RISC-V annotation classifier mapping common call/jump/return mnemonics into shared perf operand handlers.
- Important symbols/deps: `riscv64__associate_ins_ops()` treats `jal`, `jr`, and `call` as calls, `ret` as return, and any `j*`/`b*` as jump; `arch__new_riscv64()` installs the callback and `#` comment character; depends only on `disasm.h` plus allocator helpers here.
- Risks/study notes: highly heuristic; mapping `jr` to `call_ops` is broad and may conflate indirect jumps with call-like flow depending on assembler output.

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-s390.c`
- Purpose/integration: s390 arch plug-in adds custom parsing for call targets and PC-relative load/store-like moves, plus simple cpuid parsing for arch metadata.
- Important symbols/deps: `s390_call__parse()` resolves `,addr<sym>` call syntax into `ops->target`; `s390_mov__parse()` splits `source,target` strings and captures target symbol names; `s390__associate_ins_ops()` overrides generic jump detection for `bras/brasl/basr`, `br`, and `*rl` moves; depends on annotate/data/disasm/map/symbol/thread helpers.
- Risks/study notes: instruction classification is permissive (`strchr(name, 'j')` and broad branch prefixes); `arch__new_s390()` returns `NULL` on cpuid parse failure without freeing `arch`; `s390__cpuid_parse()` only preserves `family` and drops parsed model strings.

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-sparc.c`
- Purpose/integration: SPARC classifier that recognizes calls/returns/moves and validates integer/register/floating branch condition suffixes before assigning jump ops.
- Important symbols/deps: condition tables live in `is_branch_cond()`, `is_branch_reg_cond()`, and `is_branch_float_cond()`; `sparc__associate_instruction_ops()` strips `cw`/`cx` prefixes and handles `b*`, `br*`, and `fb*`; `arch__new_sparc()` wires it into perf with `#` comments.
- Risks/study notes: condition matching is fully hardcoded and therefore brittle to assembler variants or missed aliases; no operand parsing here, only mnemonic classification.

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-x86.c`
- Purpose/integration: Main x86 annotation backend; provides a sorted mnemonic table, CPUID-based macro-fusion heuristics, and a large DWARF-backed instruction-state tracker used by typed memory annotation.
- Important symbols/deps: `x86__instructions[]` maps mnemonics to `mov/call/jump/ret/lock/...` ops; `x86__cpuid_parse()` selects `amd__ins_is_fused()` vs `intel__ins_is_fused()`; `update_insn_state_x86()` tracks register/stack/global/per-cpu types across `call/add/sub/lea/mov` and invalidates pointer state on destructive ALU ops; depends heavily on `annotate-data.h`, `disasm.h`, `map.h`, `dso.h`, `symbol.h`, `string2.h`.
- Risks/study notes: logic is intentionally x86/Linux-kernel specific in places (`%gs:40` canary, percpu via `%gs`, caller-saved register set, DWARF reg numbers); many string-prefix checks mean behavior follows disassembler spelling closely; debug build asserts the instruction table remains sorted.

## `sources/bpf-next/tools/perf/util/annotate-data.c`
- Purpose/integration: Core typed-memory annotation engine; resolves a memory access `(ip, reg/addr, offset)` to a DWARF type, caches discovered types/global vars, tracks register/stack state through instructions, and builds per-type sample histograms.
- Important symbols/deps: key flows are `find_data_type()` -> `find_data_type_die()` -> direct DWARF lookup or `find_data_type_block()` instruction tracking; `type_state`, stack/global-var caches, `annotated_data_type` RB trees, and member expansion (`add_member_types()`) are central; depends on libdw-facing helpers from `debuginfo.h`, disassembly context from `annotate.h`, symbol/map/thread APIs, and `symbol_conf`.
- Risks/study notes: several performance-heavy paths are visible, especially lazy full-CU global-var collection and block traversal; type dedup keys only on `(type_name,size)`, so distinct same-named types across CUs can coalesce; instruction tracking currently only activates for x86/powerpc and contains multiple bailout paths for ambiguous states.

## `sources/bpf-next/tools/perf/util/annotate-data.h`
- Purpose/integration: Public interface and data model for typed annotation, exposing state kinds, tracked register/stack state, data-type trees, histograms, debug stats, and APIs used by `annotate.c` and arch backends.
- Important symbols/deps: `enum type_state_kind`, `struct data_loc_info`, `struct annotated_data_type`, `struct type_state{,_reg,_stack}`, `TYPE_STATE_MAX_REGS`, and APIs like `find_data_type()`, `annotated_data_type__update_samples()`, `get_global_var_type()`, `annotated_data_type__get_member_name()`; most DWARF-heavy pieces are conditional on `HAVE_LIBDW_SUPPORT`.
- Risks/study notes: header documents that register tracking must be cross-arch and caps at 32 registers; non-libdw fallback stubs return failure/no-op, so typed annotation silently disappears when built without libdw.

## `sources/bpf-next/tools/perf/util/annotate.c`
- Purpose/integration: Main perf annotation engine; manages disassembly-backed source views, sample/period histograms, IPC and branch-counter aggregation, typed-memory lookup per sample, config parsing, output formatting, and basic-block discovery.
- Important symbols/deps: major areas are `symbol__annotate{,2}()`, histogram accounting (`__symbol__inc_addr_samples`, `symbol__account_cycles`), rendering (`annotation_line__print`, `annotation_line__write`), data-type lookup glue (`hist_entry__get_data_type`, `annotate_get_insn_location`, `annotate_calc_pcrel`), and BFS basic-block search via `annotate_get_basic_blocks()`; depends broadly on UI, maps/symbols, debuginfo, events, branches, and arch helpers.
- Risks/study notes: `di_cache` is explicitly only safe in single-threaded use and guarded by `assert(perf_singlethreaded)`; operand extraction is generic but still strongly shaped by x86 syntax and special-cased powerpc/x86 segments; basic-block traversal has a FIXME for conditional-jump detection and currently treats non-`jmp` jumps as conditional.

## `sources/bpf-next/tools/perf/util/annotate.h`
- Purpose/integration: Shared annotation API/types header covering user options, disassembly line representation, per-symbol histograms, branch/IPC data, output callbacks, operand-location structs, and typed/basic-block helper entry points.
- Important symbols/deps: `struct annotation_options`, `struct disasm_line`, `struct annotation_line`, `struct annotated_source`, `struct annotated_branch`, `struct annotated_op_loc`, `struct annotated_basic_block`, plus inline helpers such as `disasm_line__has_local_offset()`, `annotation__histogram()`, and `annotation__pcnt_width()`.
- Risks/study notes: this header shows how many subsystems couple through annotation state: disassembly, UI formatting, branch stats, data typing, and locking; several behaviors are option-controlled globals via `annotate_opts` and `symbol_conf`, so caller ordering matters.

## `sources/bpf-next/tools/perf/util/arm-spe-decoder/arm-spe-decoder.c`
- Purpose/integration: Record-level Arm SPE decoder; consumes packet stream fragments from a caller-supplied `get_trace()` callback and assembles higher-level `arm_spe_record` entries used by perf AUX tracing.
- Important symbols/deps: `arm_spe_calc_ip()` canonicalizes address payloads for instruction/branch/data virtual/data physical packets; `arm_spe_get_next_packet()` loops over padding and advances bytewise on malformed packets; `arm_spe_read_record()` accumulates fields like IPs, latency, context, op flags, events, and data source until a timestamp or end packet seals the record; depends on `arm-spe-pkt-decoder.h`, `auxtrace.h`, `debug.h`.
- Risks/study notes: malformed packets cause one-byte resynchronization and `-EBADMSG`, which is robust but can discard framing aggressively; address fixups embed architecture-specific assumptions about tagged addresses and EL1/EL2 kernel-space sign extension.

## `sources/bpf-next/tools/perf/util/arm-spe-decoder/arm-spe-decoder.h`
- Purpose/integration: Public API and bit definitions for Arm SPE record decoding, including event masks, decoded operation classes, record/buffer/decoder structs, and constructor/decode entry points.
- Important symbols/deps: exported flags include `ARM_SPE_*` event bits and `enum arm_spe_op_type` / secondary op enums; `struct arm_spe_record` is the canonical decoded output; `struct arm_spe_params` abstracts trace delivery; includes `arm-spe-pkt-decoder.h`.
- Risks/study notes: op taxonomy is a packed bitfield contract shared with decoder logic, so additions must stay synchronized with packet interpretation in `arm-spe-decoder.c`.

## `sources/bpf-next/tools/perf/util/arm-spe-decoder/arm-spe-pkt-decoder.c`
- Purpose/integration: Low-level Arm SPE packet parser and formatter; turns raw bytes into typed packets and can stringify them for debugging/dumps.
- Important symbols/deps: `arm_spe_get_packet()` / `arm_spe_do_get_packet()` dispatch on header formats, with helpers for timestamp/events/source/context/op-type/address/counter/alignment; `arm_spe_pkt_desc()` and its subhelpers render human-readable packet descriptions; relies on macros from `arm-spe-pkt-decoder.h` plus endian/unaligned helpers.
- Risks/study notes: parser correctness depends on header-mask constants and packet-length decoding staying aligned with the architecture spec; unknown/invalid packets fall back to raw dump formatting rather than hard failure, which is good for diagnostics but can hide partial decode issues upstream.

## `sources/bpf-next/tools/perf/util/arm-spe-decoder/arm-spe-pkt-decoder.h`
- Purpose/integration: Spec-facing constants/macros for Arm SPE packet decoding: packet kinds, header encodings, address/context/counter/event/op bitfields, and parser return codes.
- Important symbols/deps: defines `struct arm_spe_pkt`, `enum arm_spe_pkt_type`, `ARM_SPE_NEED_MORE_BYTES`, `ARM_SPE_BAD_PACKET`, header masks like `SPE_HEADER0_*`, address extractors, event enums, and op-subclass macros used by both packet and record decoders.
- Risks/study notes: this header is effectively the ABI between raw trace bytes and decoder logic; macros such as subclass checks and EVL/ETS reconstruction are dense and deserve cross-checking against the Arm SPE spec when extending support.
