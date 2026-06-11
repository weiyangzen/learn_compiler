# Research: sources/binutils-gdb/gprofng/src/DbeSession.cc

Source group: `group-000465-6a3aeb6ff32d`
Grouped report: `Docs/researches/groups/group-000465-6a3aeb6ff32d_research.md`

## `sources/binutils-gdb/gprofng/src/DbeSession.cc`
Purpose: core session manager for loaded experiments, views, objects, metrics, search paths, dynamic properties, pseudo-objects, and lookup/index infrastructure.

Important symbols/configuration:
- Global singleton `dbeSession`; static `platform` chosen at compile time.
- Constructor deep-initializes settings copy, master vectors/maps, property descriptors, built-in index objects, ELF init, and session defaults.
- `init()` seeds built-in metrics, special load objects/functions/data objects, hash tables, and tab/search-path state.
- Experiment management: `open_experiment`, `setExperimentsGroups`, `drop_experiment`, descendant loading, group handling.
- Object registries: `getDbeFile`, `get_JarFile`, `createLoadObject`, `createSourceFile`, `createFunction`, `createDataObject`, `createIndexObject`.
- Metrics: register/find/drop base metrics and maintain `reg_metrics_tree`.
- Path/search machinery: `set_search_path`, classpath, pathmaps, `set_need_refind`.
- Query/name resolution: `map_Nameto*`, regex match helpers, `ql_parse`, dynamic property registration.

Dependencies: nearly every major gprofng subsystem shown here: experiments, views, expressions, ELF, metrics, memory space, index objects, files/jars, IO/heap activity, parser (`QLParser.tab.hh`), threading (`DbeThreadPool`), settings, utility/i18n helpers.

Integration role: this is the central state hub tying raw experiment ingestion to view-layer queries and UI/CLI-visible behavior.

Risks:
- Very large responsibility surface; lifecycle and invariants are spread across many subsystems.
- Heavy manual ownership with many `new`/`delete`/`destroy` calls and raw `char*`.
- Uses `system("/bin/rm -rf ...")` for temporary/default experiment cleanup; the visible code builds command strings directly from stored paths.
- `open_experiment` parallelizes descendant `read_experiment_data` with a custom thread pool; thread-safety depends on deeper experiment/object code not shown here.
- Name resolution and matching logic is heuristic-heavy, especially for functions and Fortran/C++ forms.

Study notes: read in layers:
1. constructor/`init()` for global state and built-ins,
2. experiment/group lifecycle,
3. object creation registries,
4. metric registration,
5. search path and file resolution interactions,
6. name/query helpers and dynamic index/property machinery.
