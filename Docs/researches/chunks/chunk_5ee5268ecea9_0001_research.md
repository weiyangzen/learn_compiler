# Chunk Research: chunk_5ee5268ecea9_0001

Source path: `sources/linux/lib/test_bpf.c`
Line range: 1-10903

## Scope and Purpose

This chunk is the opening and largest test-definition shard for the kernel module `lib/test_bpf.c`, a self-test suite for classic BPF socket filters and internal/eBPF interpreter/JIT behavior. It defines the common `struct bpf_test` descriptor, constants and flags used by the eventual runner, many dynamic program-generation helpers, and the first portion of the global `tests[]` table.

Visible tests cover classic BPF register transfer, ALU, packet load, ancillary skb metadata, verifier rejection cases, JIT stress cases, eBPF ALU/JMP/memory/atomic/endian semantics, large generated programs, and the beginning of fragmented skb `LD_IND`/`LD_ABS` cases. The chunk ends mid-table at the `LD_ABS word mixed head/frag` test that starts after line 10903.

## APIs and Data Structures

- `struct bpf_test` is the central test case contract. It stores `descr`, a union of inline classic `struct sock_filter insns[MAX_INSNS]`, inline internal `struct bpf_insn insns_int[MAX_INSNS]`, or dynamically allocated `ptr.insns/ptr.len`, an `aux` flag byte, inline packet `data`, up to `MAX_SUBTESTS` expected `{data_size, result}` pairs, optional `fill_helper`, `expected_errcode`, optional `frag_data`, explicit `stack_depth`, and custom `nr_testruns`.
- Type flags are `CLASSIC` and `INTERNAL`, masked by `TEST_TYPE_MASK`; visible auxiliary flags include `FLAG_NO_DATA`, `FLAG_EXPECTED_FAIL`, `FLAG_SKB_FRAG`, `FLAG_VERIFIER_ZEXT`, and `FLAG_LARGE_MEM`.
- Constants define harness sizing and synthetic skb metadata: `MAX_SUBTESTS`, `MAX_TESTRUNS`, `MAX_DATA`, `MAX_INSNS`, `MAX_K`, `SKB_TYPE`, `SKB_MARK`, `SKB_HASH`, `SKB_QUEUE_MAP`, VLAN constants, and device identity constants.
- Register aliases `R0` through `R10` map to `BPF_REG_*` for compact internal/eBPF instruction definitions.
- This chunk relies heavily on kernel BPF instruction-construction macros from included headers: `BPF_STMT`, `BPF_JUMP`, `__BPF_STMT`, `__BPF_JUMP`, `BPF_ALU*_IMM`, `BPF_ALU*_REG`, `BPF_JMP*_IMM`, `BPF_JMP*_REG`, `BPF_LD_IMM64`, `BPF_STX_MEM`, `BPF_ST_MEM`, `BPF_LDX_MEM`, `BPF_LDX_MEMSX`, `BPF_ATOMIC_OP`, `BPF_EXIT_INSN`, `BPF_ENDIAN`, `BPF_BSWAP`, and related helpers.
- Dynamic helpers use kernel allocation and utility APIs including `kmalloc_objs`, `kmalloc_array`, `prandom_seed_state`, `prandom_u32_state`, `memcpy`, `div64_u64`, `div64_u64_rem`, `BUG_ON`, `ARRAY_SIZE`, `BIT`, and byte-order macros such as `cpu_to_be16`, `cpu_to_le64`.

## Dynamic Fill Helpers

The fill helpers materialize large or generated BPF programs into `self->u.ptr` and return `0` or `-ENOMEM`.

- `bpf_fill_maxinsns1` through `bpf_fill_maxinsns13` generate classic or internal programs around `BPF_MAXINSNS`: maximum literal returns, repeated literals, deterministic random adds, one-too-many instruction rejection, long jumps, ancillary loads, CPU calls, jump-heavy layouts, backward jumps, edge-hopping patterns, MSH-heavy programs, and `ld_abs+get_processor_id`.
- `__bpf_fill_ja` and `bpf_fill_ja` create jump/gap patterns intended to stress classic JIT branch layout passes.
- `__bpf_fill_stxdw`, `bpf_fill_stxw`, and `bpf_fill_stxdw` allocate internal programs that repeatedly use atomic add (`BPF_STX_XADD`) against stack memory and set `stack_depth = 40`.
- `__bpf_ld_imm64` copies a two-instruction immediate load into a caller buffer and returns its instruction count. Most generated internal programs depend on this helper.
- `__bpf_fill_max_jmp` and its wrappers create very large internal programs with a branch offset around `S16_MAX`, mixing ALU32/ALU64 operations to force native JIT branch-conversion behavior.
- `__bpf_alu_result` computes reference results for MOV/AND/OR/XOR/LSH/RSH/ARSH/ADD/SUB/MUL/DIV/MOD. It returns false for divide or modulo by zero, which causes emitters to skip invalid cases.
- `__bpf_fill_alu_shift` and `__bpf_fill_alu_shift_same_reg` generate exhaustive shift tests across legal shift counts for 32-bit and 64-bit immediate/register forms, including source-equals-destination cases.
- `value`, `__bpf_fill_pattern`, `PATTERN_BLOCK1`, `PATTERN_BLOCK2`, and `NR_PATTERN_RUNS` form a generic operand-pattern generator around power-of-two magnitudes and sign combinations.
- ALU emitters and wrappers (`__bpf_emit_alu64_imm`, `__bpf_emit_alu32_imm`, `__bpf_emit_alu64_reg`, `__bpf_emit_alu32_reg`, plus many `bpf_fill_alu*`) generate self-checking programs for MOV, bitwise ops, shifts, ADD, SUB, MUL, DIV, and MOD.
- Register-preservation stress helpers `__bpf_fill_alu_imm_regs` and `__bpf_fill_alu_reg_pairs` check all destination/source register choices for complex ALU implementations that may lower to helper calls or calling-convention-sensitive sequences.
- Atomic helpers `__bpf_emit_atomic64`, `__bpf_emit_atomic32`, `__bpf_emit_cmpxchg64`, `__bpf_emit_cmpxchg32`, `__bpf_fill_atomic64`, `__bpf_fill_atomic32`, and `__bpf_fill_atomic_reg_pairs` generate exhaustive atomic update/fetch/xchg/cmpxchg tests, including aliasing cases across all register pairs.
- `bpf_fill_ld_imm64_magn` and `__bpf_fill_ld_imm64_bytes` generate immediate-load stress programs across magnitude and byte-pattern classes.
- `__bpf_match_jmp_cond`, `__bpf_emit_jmp_*`, and `__bpf_fill_jmp*` generate self-checking JMP/JMP32 programs for signed and unsigned conditions.
- `__bpf_fill_staggered_jumps` plus its many wrappers generate a deliberately difficult pattern of alternating forward and backward jumps. `MAX_STAGGERED_JMP_SIZE` and `NR_STAGGERED_JMP_RUNS` tune maximum size and runtime.

## Visible Test Table Contents

`static struct bpf_test tests[]` begins in this chunk and continues past it. Visible entries include:

- Classic BPF basics: `TAX`, `TXA`, arithmetic and bitwise combinations, `LD_IMM_0`, `LD_IND`, `LD_ABS`, negative/large offsets, memory spill/fill, `RET_A`, classic conditional jumps, `JSET`, and `M[]` scratch-memory tests.
- Classic skb/ancillary access: link-layer and network offsets (`SKF_LL_OFF`, `SKF_NET_OFF`), packet type, mark, rxhash, queue, protocol, VLAN tag and presence, device ifindex and hardware type, CPU, netlink attributes, payload offset, and `SKF_AD_ALU_XOR_X`.
- Classic tcpdump-derived programs: `tcpdump port 22` and `tcpdump complex`, using realistic Ethernet/IP/TCP data to exercise pcap-style filters.
- Expected classic checker failures: missing return, divide-by-zero constant, unsupported socket-filter instruction, out-of-range spill/fill, `RET X`, `LDX + RET X`, and `SKF_AD_MAX`.
- Internal/eBPF ALU and JIT basics: trivial arithmetic, multiplication edge cases, large register-combination ADD/SUB/XOR/MUL programs, MOV register and immediate behavior, 64-bit immediate load, mixed ALU sequence, and register shift behavior.
- 32-bit-only context pointer test under `CONFIG_32BIT`.
- eBPF MOV/MOVSX, ADD/SUB/MUL/DIV/MOD, signed DIV/MOD via `off=1`, AND/OR/XOR, LSH/RSH/ARSH, NEG, and immediate sign/zero-extension cases.
- Endian and byte-swap tests: `BPF_ENDIAN` from big/little endian for 16/32/64-bit widths and `BPF_BSWAP` variants, with expected values depending on CPU byte order macros.
- Memory access tests: `BPF_LDX_MEM` for byte/half/word/doubleword loads, negative and large positive offsets, unaligned positive offsets, `FLAG_LARGE_MEM` backing buffers, `BPF_LDX_MEMSX` sign-extending loads, `BPF_STX_MEM`, `BPF_ST_MEM`, and explicit stack-depth declarations.
- Atomic table tests: generated macro cases for `BPF_ADD`, `BPF_AND`, `BPF_OR`, `BPF_XOR`, `BPF_XCHG`, fetch and non-fetch modes, both `BPF_W` and `BPF_DW`; explicit `BPF_CMPXCHG` success/failure return/store/side-effect cases.
- JMP/JMP32 tests: immediate and register forms for equality, inequality, bit-set, unsigned comparisons, signed comparisons, unconditional `JA`, backward jumps, value-walk signed paths, and jumps over `BPF_LD_IMM64` pairs.
- Large generated test entries: `BPF_MAXINSNS` variants and `JMP_JA: Jump, gap, jump, ...` bind the fill helpers to table entries.
- Fragmented skb tests begin near the end: `LD_IND` byte/halfword/word in frags, mixed head/frag `LD_IND`, and visible `LD_ABS` byte/halfword/word plus mixed head/frag halfword.

## Control Flow

The visible code is mostly declarative data plus code generators. For static tests, the eventual runner will use the `aux` type to decide whether to compile classic filters or allocate/select runtime for internal programs. For generated tests, the runner must call `fill_helper` before compilation; helpers allocate instruction arrays, set `self->u.ptr.insns` and `self->u.ptr.len`, and sometimes mutate `stack_depth`.

Most generated internal programs are self-checking. They initialize registers and/or stack memory, execute the operation being tested, compare against an embedded reference value, and exit early on mismatch. Many failure paths place `0` or `__LINE__` in `R0`; successful paths usually return `1`, `0`, or a documented expected result in the table.

The table-level `test[]` array maps each test to one or more data sizes and expected return values. Classic packet tests use inline `data` and, when `FLAG_SKB_FRAG` is set, `frag_data`; `FLAG_NO_DATA` indicates tests that do not require packet payload. `FLAG_EXPECTED_FAIL` reverses compile/checker expectations and uses `expected_errcode` for the expected creation failure.

Generated pattern helpers follow a two-pass sizing/emitting pattern: emitters return a maximum instruction count when called with `insns == NULL`, then `__bpf_fill_pattern` allocates enough space and calls the emitter for every operand combination.

## State and Mutation

- The only persistent global state visible in this chunk is the static `tests[]` array and preprocessor-generated test entries.
- `fill_helper` functions mutate the corresponding `struct bpf_test` in place, especially `u.ptr`, `u.ptr.len`, `stack_depth`, and sometimes expected runtime assumptions through `test[0].result`.
- Dynamic helpers allocate kernel memory that must be released by later code outside this chunk.
- `__bpf_fill_staggered_jumps` reads `self->test[0].result` as its size parameter plus one; table entries that use it must initialize `result` coherently.
- Atomic and memory tests use BPF stack locations such as `R10 - 40`; corresponding `.stack_depth` values must remain consistent because these internal tests bypass the ordinary verifier.
- `FLAG_LARGE_MEM` entries expect the later data-generation path to provide a larger backing memory region than `MAX_DATA`.
- Endian-dependent expected results are compiled through `#ifdef __BIG_ENDIAN` or `cpu_to_*` macros rather than runtime branching.

## Dependencies

This chunk depends on Linux kernel BPF, networking, skb, device, random, highmem, and scheduler headers. It also depends on BPF core/JIT behavior implemented outside this file:

- Classic filter creation and conversion from `struct sock_filter` are not visible in this chunk.
- Internal/eBPF program allocation, runtime selection, and execution are outside this range.
- Synthetic skb construction, fragmented skb setup, large-memory test data, and test loop control are outside this range.
- Macros such as `BPF_MOVSX32_REG`, `BPF_ALU32_REG_OFF`, `BPF_ALU64_IMM_OFF`, `BPF_LDX_MEMSX`, and atomic op encodings must match the kernel BPF instruction ABI.

## Risks and Edge Cases

- Many generated programs rely on exact instruction counts and use `BUG_ON` when the generated count differs. Any macro expansion semantic change can turn a test into a kernel BUG during module initialization.
- This suite manually sets `stack_depth` for internal programs because it bypasses verifier analysis. Missing or stale stack depth can produce invalid runtime behavior.
- `__bpf_alu_result` implements the reference model for many generated tests; a bug there can make generator tests agree with an incorrect expectation.
- Immediate sign extension, ALU32 zero extension, and endian handling are frequent test themes and high-risk areas for architecture-specific JIT regressions.
- Branch conversion and staggered jump tests intentionally stress native branch offset limits. Architecture-specific JITs can fail here even when interpreter behavior is correct.
- `FLAG_LARGE_MEM` tests depend on later data allocation with enough headroom for positive offsets as large as 32768.
- Fragmented skb tests straddle the chunk boundary. Correct interpretation requires later code that constructs frags and the continuation of the test table.
- Some descriptions contain apparent copy/paste mismatches, such as `ALU64_OR_K: dst = 0x0` near a MOV test and some `JMP_JGT_K` labels for less-than tests. The instruction bodies and expected results are more authoritative than descriptions.

## Unresolved Cross-Chunk References

- The module runner functions that compile, execute, time, release, and summarize tests are after this chunk.
- The lifecycle for freeing `u.ptr.insns` allocated by fill helpers is after this chunk.
- Synthetic skb setup, `FLAG_SKB_FRAG` handling, `FLAG_LARGE_MEM` backing allocation, and metadata initialization using `SKB_*` constants are after this chunk.
- The `tests[]` table is incomplete at line 10903. It continues with `LD_ABS word mixed head/frag` and likely more classic packet-load cases.
- Module parameters, test filtering, tail-call tests, and `module_init/module_exit` are outside this chunk.
