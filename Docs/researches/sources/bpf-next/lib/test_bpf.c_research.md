# Research: sources/bpf-next/lib/test_bpf.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/lib/test_bpf.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/lib/test_bpf.c/chunk-9f175a164d34-00001-of-00002_research.md` |
| 2 | 262144-376646 | `Docs/researches/chunks/sources/bpf-next/lib/test_bpf.c/chunk-9f175a164d34-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9f175a164d34-00001-of-00002`

## `sources/bpf-next/lib/test_bpf.c`

This chunk is the front half of a Linux kernel BPF test module for exercising the classic BPF interpreter, eBPF interpreter, and JIT back ends. It defines the test case model, many program generators, and the beginning of the static `tests[]` catalog.

Important configuration and symbols:

- `MAX_SUBTESTS`, `MAX_TESTRUNS`, `MAX_DATA`, `MAX_INSNS`, `MAX_K` bound test metadata, input buffers, and inline instruction arrays.
- `SKB_*` constants provide deterministic fake `sk_buff` metadata for ancillary classic-BPF loads such as mark, hash, VLAN, ifindex, device type, and packet type.
- `R0` through `R10` alias eBPF registers for compact test definitions.
- Test flags include `FLAG_NO_DATA`, `FLAG_EXPECTED_FAIL`, `FLAG_SKB_FRAG`, `FLAG_VERIFIER_ZEXT`, and `FLAG_LARGE_MEM`.
- Test classes are `CLASSIC` for old socket-filter BPF and `INTERNAL` for eBPF/internal instruction tests.
- `struct bpf_test` is the central descriptor. It stores the description, either inline classic/eBPF instructions or dynamically allocated instruction pointers, input data, expected subtest results, optional `fill_helper`, expected error code, fragment data, eBPF stack depth, and custom run count.

The helper generators create large or systematic instruction streams that would be impractical to write inline. The `bpf_fill_maxinsns*` family stresses instruction-count limits, long jumps, dense transformations, `BPF_MAXINSNS`, MSH handling, and classic/eBPF jump behavior. `__bpf_fill_max_jmp()` creates very large eBPF programs to trigger JIT branch-conversion paths. `__bpf_fill_alu_shift()`, `__bpf_fill_pattern()`, and the many `bpf_fill_alu*` wrappers generate exhaustive ALU and shift coverage over 32-bit/64-bit, immediate/register, signed/unsigned, and edge-magnitude operands. `__bpf_alu_result()` is the local reference evaluator used by those generated programs.

Atomic coverage is substantial. `__bpf_emit_atomic64()`, `__bpf_emit_atomic32()`, `__bpf_emit_cmpxchg64()`, and `__bpf_emit_cmpxchg32()` emit self-checking eBPF programs for atomic arithmetic, fetch semantics, exchange, and compare-exchange. `__bpf_fill_atomic_reg_pairs()` then expands this across register aliasing combinations, checking that JITs preserve operands, destination registers, `R0`, and memory contents correctly.

Jump testing is similarly systematic. `__bpf_match_jmp_cond()` is the reference predicate for unsigned, signed, equality, inequality, and bit-test jumps. The `__bpf_emit_jmp*` and `__bpf_fill_jmp*` helpers generate immediate/register and 32-bit/64-bit jump tests. `__bpf_fill_staggered_jumps()` builds a deliberately difficult forward/backward jump pattern designed to stress native branch offset recalculation in JITs.

The visible `tests[]` entries cover:

- Classic BPF register transfer, arithmetic, memory scratch slots, jumps, packet absolute/indirect loads, tcpdump-style filters, ancillary `SKF_AD_*` loads, and checker failures.
- eBPF ALU behavior across MOV/ADD/SUB/MUL/DIV/MOD/AND/OR/XOR/LSH/RSH/ARSH/NEG, including zero-extension and sign-extension distinctions.
- Signed division/modulo via `off = 1`.
- Endianness conversions with `BPF_ENDIAN()` and `BPF_BSWAP()`.
- Memory load/store widths `B/H/W/DW`, sign-extending loads, unaligned and large offsets, stack-depth annotations, and endian-dependent expected values.
- Atomic operation macro expansions for `BPF_W` and `BPF_DW`, with and without `BPF_FETCH`, plus explicit `BPF_CMPXCHG` tests.
- Conditional compilation for `CONFIG_32BIT` and `__BIG_ENDIAN`.

Dependencies are kernel-internal: `linux/filter.h`, `linux/bpf.h`, `linux/skbuff.h`, `linux/netdevice.h`, VLAN and random APIs, allocation helpers, endian helpers, and BPF instruction macros. The file is tightly coupled to Linux BPF ABI encoding and JIT semantics.

Integration role: this chunk defines the test data and generated programs consumed by later runner code not visible here. The runner likely allocates/fills instructions, builds fake packet or memory contexts, invokes interpreter/JIT execution, and compares returned `R0`/classic return values against `test[]`.

Risks and maintenance notes:

- Many generated tests bypass the verifier assumptions explicitly; `stack_depth` and `FLAG_VERIFIER_ZEXT`-style metadata must stay aligned with generated eBPF.
- `BUG_ON(i != len)` and `BUG_ON(i > len)` make length accounting critical when changing emitters.
- Several expected values depend on host endianness or `CONFIG_32BIT`.
- Signed division/modulo avoids verifier-invalid cases such as divide by zero and signed divide by `-1`.
- Large dynamic allocations via `kmalloc_objs()`/`kmalloc_array()` can fail and must return `-ENOMEM`.
- Test descriptions often target JIT backend edge cases rather than just interpreter semantics; simplifying instruction sequences may reduce architecture coverage.

### Chunk 2: `chunk-9f175a164d34-00002-of-00002`

## `sources/bpf-next/lib/test_bpf.c`

This chunk is the latter part of the kernel BPF interpreter/JIT test module. It defines many `struct bpf_test` entries plus the runtime harness that builds BPF programs, creates test packet data, runs programs repeatedly, and reports pass/fail status from module init.

Purpose:
- Exercises classic BPF packet loads (`LD_ABS`, `LD_IND`, `LDX_MSH`) across linear SKBs, fragmented SKBs, mixed head/frag reads, negative offsets, unaligned loads, and out-of-bounds behavior.
- Exercises eBPF internal instruction sequences for ALU, atomic, jump, sign-extension, zero-extension, tail-call, register-clobbering, and long/staggered branch behavior.
- Includes separate `skb_segment()` regression tests for GSO/frag-list SKB layouts.

Important symbols/configuration:
- Test flags visible here include `CLASSIC`, `INTERNAL`, `FLAG_SKB_FRAG`, `FLAG_NO_DATA`, `FLAG_LARGE_MEM`, `FLAG_EXPECTED_FAIL`, and `FLAG_VERIFIER_ZEXT`.
- `tests[]` entries use either classic `struct sock_filter` instructions in `.u.insns`, eBPF `struct bpf_insn` instructions in `.u.insns_int`, or generated programs via `.fill_helper`.
- `BPF_TEST_CLOBBER_ALU()` and `BPF_TEST_CLOBBER_ATOMIC()` generate broad register-preservation tests for ALU and atomic operations.
- `BPF_ALU32_SRC_ZEXT()`, `BPF_ATOMIC32_SRC_ZEXT()`, `BPF_JMP32_IMM_ZEXT()`, and `BPF_JMP32_REG_ZEXT()` check that 32-bit operations do not destructively zero-extend source/destination operands in place.
- Module parameters:
  - `test_suite`: selects `test_bpf`, `test_tail_calls`, or `test_skb_segment`.
  - `test_id`: selects one test by numeric index.
  - `test_name`: selects one test by description.
  - `test_range[2]`: limits execution to an inclusive index range.

Dependencies:
- Kernel BPF APIs: `bpf_prog_create`, `bpf_prog_alloc`, `bpf_prog_select_runtime`, `bpf_prog_run`, `bpf_prog_destroy`, `bpf_prog_free`.
- SKB/network APIs: `alloc_skb`, `dev_alloc_skb`, `__skb_put_data`, `skb_add_rx_frag`, `skb_segment`, `skb_reset_mac_header`, `skb_set_network_header`, `skb_shinfo`, `kfree_skb`, `kfree_skb_list`.
- Kernel memory/time/scheduling APIs: `kmalloc`, `kfree`, `alloc_page`, `__free_page`, `page_address`, `ktime_get_ns`, `migrate_disable`, `migrate_enable`, `cond_resched`.
- BPF instruction construction macros such as `BPF_STMT`, `BPF_JUMP`, `BPF_ALU64_IMM`, `BPF_ALU32_REG`, `BPF_JMP_IMM`, `BPF_JMP32_IMM`, `BPF_ATOMIC_OP`, `BPF_LD_IMM64`, and `BPF_EXIT_INSN`.

Integration role:
- `test_bpf_init()` is the module entry point. It validates module parameters, prepares the selected test range, then runs one or more suites.
- `test_bpf()` iterates `tests[]`, optionally invokes a `fill_helper`, compiles/selects runtime for the program, runs subtests, frees generated instruction buffers, and reports aggregate JIT/pass/fail counts.
- `generate_filter()` handles the key split between classic BPF and internal eBPF tests. Classic filters go through `bpf_prog_create`; internal eBPF tests are allocated directly and passed to `bpf_prog_select_runtime`.
- `run_one()` and `__run_one()` provide repeated execution and average timing. `run_one()` also manages per-subtest data generation and expected-result comparison.
- Tail-call tests build a synthetic `bpf_array` program table, relocate `TAIL_CALL_MARKER` placeholders to table pointers and indices, patch selected helper calls, then verify tail-call success and failure paths.
- `test_skb_segment()` runs focused SKB segmentation cases separate from BPF program execution.

Risks and edge cases:
- Many tests target architecture-specific JIT bugs: register clobbering around helper/function-call implementations, immediate sign-extension, destructive zero-extension, unaligned packet loads, long jump rewriting, and tail-call state preservation.
- Some visible macro cleanup names appear inconsistent: `#undef BPF_JMP2_IMM_ZEXT` and `#undef BPF_JMP2_REG_ZEXT` do not match the defined macro names. In this chunk alone that is harmless because later code does not redefine those exact names, but it is a maintenance trap.
- `generate_test_data()` copies `MAX_DATA` bytes from `test->frag_data` into an allocated page for fragmented SKB tests, so the surrounding struct layout must ensure `frag_data` is at least that size.
- `prepare_tail_call_tests()` mutates copied instruction streams after allocation. Incorrect marker relocation would silently change tail-call target behavior.
- `BPF_CALL_REL` helper patching falls back to a NOP if the emitted relative call cannot address the requested function, which means some call-clobbering coverage can be skipped depending on address reachability.

Study notes:
- Classic BPF packet loads return zero on out-of-bounds packet access in these tests, while verifier-rejected negative absolute offsets are modeled with `FLAG_EXPECTED_FAIL` and `expected_errcode = -EINVAL`.
- `SKF_LL_OFF` is used to encode special negative-offset packet access cases for link-layer header reads.
- `INTERNAL` tests bypass normal verifier compatibility checks and directly exercise interpreter/JIT runtime behavior, making this file useful for studying backend correctness rather than verifier policy.
- The tail-call suite is a compact reference for how kernel tests synthesize BPF program arrays and patch pseudo tail-call operands before runtime selection.
- The SKB segmentation suite is not a BPF instruction test; it lives in the same module as adjacent networking regression coverage.
