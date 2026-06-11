# Research: sources/binutils-gdb/gdb/features/sparc/sparc64-fpu.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/sparc/sparc64-fpu.xml`
SPARC64 floating-point fragment. It defines `f0`-`f31` as 32-bit singles plus `f32`, `f34`, ... `f62` as 64-bit doubles at regnums 64-79, reflecting SPARC v9’s aliased FPU layout. Integration role is critical because it fills the numbering gap before CP0 at 80. Risk is representational subtlety: the file exposes both single and double views, so consumers must understand overlap/alias semantics even though the XML itself is flat.
