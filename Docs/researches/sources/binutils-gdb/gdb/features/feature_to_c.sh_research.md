# Research: sources/binutils-gdb/gdb/features/feature_to_c.sh

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/feature_to_c.sh`
Purpose: shell wrapper that uses `feature_to_c.awk` to build a C source containing embedded XML feature arrays plus the `xml_builtin` lookup table. Important symbols/config: refuses to overwrite existing output, computes array names from basenames, emits `#include "xml-builtin.h"` and `{ basename, array }` pairs. Dependencies/integration: part of the target-description embedding toolchain, relying on AWK and predictable filename normalization. Risks/study: no temp-file/atomic-write logic and no overwrite support, so regeneration workflows must manage output paths carefully.
