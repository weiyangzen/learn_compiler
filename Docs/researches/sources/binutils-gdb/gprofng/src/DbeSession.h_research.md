# Research: sources/binutils-gdb/gprofng/src/DbeSession.h

Source group: `group-000465-6a3aeb6ff32d`
Grouped report: `Docs/researches/groups/group-000465-6a3aeb6ff32d_research.md`

## `sources/binutils-gdb/gprofng/src/DbeSession.h`
Purpose: declaration of the main session object and its public control/query surface.

Important symbols/configuration: exposes experiment/view management, load object/data object creation, metric registration, path/classpath APIs, matching/query helpers, index-space definition APIs, machine-model hooks, and many publicly accessible state members (`expGroups`, temp files, flags, comparison maps, etc.).

Dependencies: pulls in many core project headers: `vec.h`, `Histable`, `BaseMetric`, `MemorySpace`, `Settings`, `HashMap`, `Experiment`, and multiple forward declarations.

Integration role: primary internal interface used by DBE APIs, views, and object/model classes.

Risks: the public surface is very broad and mixes high-level control with direct field exposure, making invariants hard to enforce. Singleton globals (`dbeSession`) and public containers encourage tight coupling.

Study notes: use the header to map subsystems, then jump into targeted `.cc` methods. The public members reveal which data structures are truly session-global.
