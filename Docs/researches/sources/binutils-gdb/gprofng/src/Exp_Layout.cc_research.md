# Research: sources/binutils-gdb/gprofng/src/Exp_Layout.cc

Source group: `group-000467-b6b28dd2377f`
Grouped report: `Docs/researches/groups/group-000467-b6b28dd2377f_research.md`

## `sources/binutils-gdb/gprofng/src/Exp_Layout.cc`
- Purpose: binary-layout helpers for experiment packets. It decodes 32-bit and 64-bit `prusage` records, exposes microstate vectors, and provides stack-selection helpers for packet views.
- Important symbols/configuration: local ABI structs `raw_prusage_32`/`raw_prusage_64` mirror on-disk `/proc`-style usage records; `PrUsage::bind32()`/`bind64()` optionally byte-swap every field and convert `timestruc_*` to `hrtime_t` with `timestruc2hr`. `CommonPacket` carries tags, timestamp, Java-thread pointer, frame info, and native/user stacks.
- Dependencies: `CallStack`, `DbeSession`, `Function`, `Table`, `DataView`, `Histable`, experiment packet headers (`gp-experiment.h`, `data_pckts.h`), and utility macros like `SWAP_ENDIAN`, `NANOSEC`.
- Integration role: bridges raw packet bytes and higher-level analysis. `getMstateValues()` emits the fixed ordering expected by `PROP_MSTATE`/`LMS_*`; `CommonPacket::getStack()` selects native vs user vs expert stack view, including JVM-overhead and “Java unknown” fallback logic; free functions mirror that selection for `DataView` rows.
- Risks: ABI-sensitive local structs must exactly match recorded experiment formats; endian swapping is repetitive and field-by-field, so omissions would be subtle; `CommonPacket::getStack(VMODE_EXPERT)` dereferences the first user-stack PC without visible null checks; static `jvm_overhead` is an untyped global placeholder.
- Study notes: the comment says `PrUsage` expanded to 64-bit in experiment versions 6 and 7, so version-aware parsing matters; `getMstateValues()` asserts exact microstate count, which is useful when tracing layout assumptions.
