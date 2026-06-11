# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf.c

Source group: `group-004579-331edeed8684`
Grouped report: `Docs/researches/groups/group-004579-331edeed8684_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf.c`
Purpose: large selftest driver for BTF validation in libbpf/kernel BPF paths. It synthesizes raw BTF blobs, loads them with `bpf_btf_load()`, optionally creates maps/programs against them, and verifies both success cases and exact failure modes.

Important symbols/configuration:
- `struct btf_raw_test raw_tests[]`: the main corpus of positive/negative BTF loader and map-creation cases. It covers structs/unions/enums, global data sections, loops, header corruption, arrays, function types, floats, tags, enum64, 128-bit ints, and map key/value compatibility.
- `NAME_TBD`, `NAME_NTH()`, `btf_raw_create()`: placeholder/string-patching mechanism that turns compact test vectors into actual BTF string offsets.
- `load_raw_btf()`: central loader wrapper; retries with log buffer enabled if the first load fails.
- `do_test_raw()`: executes one `raw_tests[]` entry, mutates header offsets/lengths, checks expected loader failure text, and optionally validates `bpf_map_create()` behavior.
- `get_info_tests[]`, `do_test_get_info()`, `test_big_btf_info()`, `test_btf_id()`: exercise `BPF_OBJ_GET_INFO_BY_FD/ID` semantics, returned BTF bytes, kernel-side length truncation, and lifetime/refcount behavior of `btf_id`.
- `file_tests[]`, `do_test_file()`: validates ELF-parsed BTF/BTF.ext from built `.bpf.o` files, map key/value type IDs, and function info names loaded back from kernel BTF.
- Pretty-printer path: `pprint_test_template[]`, `pprint_tests_meta[]`, `set_pprint_mapv()`, `get_pprint_expected_line()`, `do_test_pprint()`. This checks bpffs pretty-print formatting for regular, LRU, and percpu maps, including bitfields, unions, enums, arrays, and optional `__int128`.
- Program info path: `info_raw_tests[]`, `do_test_info_raw()`, `test_get_finfo()`, `test_get_linfo()`. It builds raw BPF instruction streams plus BTF func/line info, then verifies loader acceptance/rejection, dead-code stripping behavior, returned func info, returned source line info, and jited line/ksym metadata.
- Dedup path: `dedup_tests[]`, `do_test_dedup()`, `btf_type_size()`. These validate `btf__dedup()` across strings, structural type equality, fwd resolution, tags, datasec/var handling, recursive typedefs, and enum/enum64 interactions.
- `test_btf()`: top-level orchestrator running all families and enabling verbose logs from `env.verbosity`.

Dependencies:
- Kernel UAPI headers: `linux/bpf.h`, `linux/btf.h`, `linux/filter.h`, `linux/unistd.h`.
- libbpf APIs: `bpf_btf_load`, `bpf_map_create`, `btf__new`, `btf__dedup`, `btf__parse_elf`, `btf__load_from_kernel_by_id`, `bpf_prog_get_info_by_fd`, `bpf_map_get_info_by_fd`.
- Selftest harness/macros from `test_progs.h`, `bpf_util.h`, and `../test_btf.h`; many helpers/macros like `CHECK`, `ASSERT_*`, `BTF_*_ENC`, `BPF_*_INSN`, `test__start_subtest()` come from those headers.

Integration role:
- This file is the main regression suite for BTF encoding, loader validation, metadata plumbing, pretty-print behavior, and dedup logic.
- It straddles userspace libbpf behavior and kernel verifier/BTF loader behavior, so it is an ABI-facing test bed rather than an isolated unit test.

Risks:
- Many assertions depend on exact log substrings such as `"Invalid name"` or `"Loop detected"`, so kernel diagnostic wording changes can break tests without semantic regressions.
- Some checks are environment-sensitive: bpffs pinning under `/sys/fs/bpf`, JIT availability, CPU count, compiled test object presence, and optional `__SIZEOF_INT128__`.
- `do_test_pprint()` hardcodes exact textual formatting of pretty-printed map contents, making it brittle to output format changes.
- Program-info tests encode dead-code expectations with bitmasks (`dead_code_mask`, `dead_func_mask`); verifier/liveness behavior shifts could invalidate them.

Study notes:
- The file is easiest to understand by test family rather than top-to-bottom: raw loader tests, GET_INFO tests, ELF/file tests, pprint tests, prog info tests, dedup tests.
- `btf_raw_create()` is the key abstraction: the rest of the file mostly feeds handcrafted `raw_types` arrays into it.
- `patch_name_tbd()` does the same placeholder substitution for line-info records after type strings have already consumed earlier string offsets.
- The dedup tests are especially useful for learning libbpf’s structural-equivalence rules and which BTF kinds are intentionally not deduplicated.
