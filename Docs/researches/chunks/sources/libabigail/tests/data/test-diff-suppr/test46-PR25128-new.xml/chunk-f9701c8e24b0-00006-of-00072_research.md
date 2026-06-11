## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is part of a large libabigail ABI XML fixture, apparently the “new” side of a suppression/diff regression test for PR25128. It describes exported ELF symbols and DWARF-derived ABI type information for an Android/Linux kernel build.

Purpose:
- Provides machine-readable ABI data for `abidiff`/libabigail tests.
- Captures both exported function symbols and variable symbols, then starts detailed ABI instructions for kernel translation units such as:
  - `/ws/android/kernel/aosp/common-mainline/common/init/main.c`
  - `/ws/android/kernel/aosp/common-mainline/common/init/version.c`

Important visible content:
- `<elf-function-symbols>` lists many globally bound, default-visible, defined kernel functions.
- Function symbols include USB networking, V4L2/media, VFS, virtio/virtqueue, vmalloc/vmap, wait/wakeup, wireless, XDP, XFRM/IPsec, xtables, xxhash, xz, zlib, and zsmalloc APIs.
- `<elf-variable-symbols>` lists exported global objects with sizes where available.
- Variable symbols include kernel masks, tracepoints, bus types, global networking tables, crypto tables, cgroup state, sysctl values, workqueues, V4L2 tables, `init_task`, `system_state`, and many subsystem operation tables.
- ABI type records include primitive declarations, arrays, enums, typedefs, structs/unions, variable declarations, and source coordinates.

Key ABI symbols/types visible:
- `system_states` enum from `include/linux/kernel.h`, with values `SYSTEM_BOOTING` through `SYSTEM_SUSPEND`.
- Global variables from `init/main.c`:
  - `loops_per_jiffy`
  - `system_state`
  - `static_key_initialized`
  - `reset_devices`
- Kernel namespace/task structures from `init/version.c`’s ABI graph:
  - `uts_namespace`
  - `kref`
  - `refcount_struct`
  - `new_utsname`
  - `ns_common`
  - `proc_ns_operations`
  - large partial `task_struct`
  - `thread_info`
  - `sched_entity`
  - `load_weight`
  - `rb_node`
  - `list_head`
  - partial `sched_statistics`

Dependencies:
- This XML depends on libabigail’s ABIXML schema and ID-reference model: later declarations refer to earlier `type-id-*` entries.
- It encodes ABI extracted from Linux kernel headers and source paths, especially ARM64-specific headers such as `arch/arm64/include/asm/thread_info.h`.
- ELF symbol sections connect named symbols to ABI declarations through `elf-symbol-id`.

Integration role:
- As a test fixture, this file is likely consumed by libabigail tests comparing an old/new ABI pair under suppression rules.
- The dense symbol list provides broad exported-kernel coverage, while the following `<abi-instr>` sections give structured type/layout details needed for ABI-difference reporting.
- Source paths and line/column metadata let diagnostics report changes against original kernel source locations.

Risks:
- Very large fixture: small accidental edits can alter expected ABI-diff behavior.
- Type IDs are positional/internal to the XML; manual edits must preserve references exactly.
- Kernel structs such as `task_struct` are configuration-sensitive. ABI layout depends on architecture, compiler, kernel config, and enabled debug/features.
- The chunk starts mid-symbol-list and ends mid-`sched_statistics`, so full document validity cannot be assessed from this partial view.

Study notes:
- Treat this primarily as generated ABI data, not handwritten source.
- Useful fields to inspect during ABI test debugging are symbol visibility/binding, object sizes, struct `size-in-bits`, member offsets, and source file/line attributes.
- For suppression-related tests, compare whether reported differences involve exported symbols, public variable sizes, or reachable type-layout changes from exported declarations.
