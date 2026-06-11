# Research: sources/binutils-gdb/gprofng/src/Function.cc

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/Function.cc`
- Purpose: implements `Function` and `JMethod`, central program-code objects representing native or Java methods, instruction lookup, source mapping, and derived-function naming.
- Important behavior:
  - Name handling: `set_name()` stores mangled/match/comparable forms, strips globalization prefixes, and demangles C++/Java-style names; `get_name()` supports mangled/short/SONAME formats.
  - Addressing: `get_addr()` combines load-object segment index with image offset; `find_dbeinstr()` and `find_previous_addr()` use binary search plus small hash caches.
  - Source mapping: `add_PC_info`, `lookup_PCInfo`, `mapPCtoLine`, `mapLineToPc`, `pushSrcFile`/`popSrcFile`, and `copy_PCInfo` maintain offset-to-line/source relationships.
  - Derived functions: `findDerivedFunctions()` decodes Oracle/OpenMP-style mangled prefixes (`_$d1`, `_$p1`, etc.) into human-readable outline/parallel/task/clone names and links back to the user function.
  - Cross-experiment comparison: `get_comparable_objs()` matches functions by `comparable_name` across comparable modules/load objects.
- Java-specific logic: `translate_method_field`/`translate_method` decode JVM signatures into readable method names; `jni_match()` heuristically matches Java methods to native `Java_...` JNI implementations.
- Dependencies: `Module`, `LoadObject`, `SourceFile`, `DbeLine`, `DbeInstr`, `DbeSession`, demangler, settings/session global state.
- Risks: extensive raw memory/state mutation; several caches depend on `size > 2048`; derived-function decoding assumes specific naming encodings; source-line sizes are incrementally maintained and sensitive to insertion order.
