## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyCompilandDumper.h`
Declares `CompilandDumper`, a `PDBSymDumper` front-end for pretty-printing compilands and selected child symbols. Key surface is `start(const PDBSymbolCompiland&, CompilandDumpFlags)` plus `Flags { Children, Symbols, Lines }` and overrides for compiland details/env, data, funcs, labels, thunks, typedefs, unknowns, and namespaces. Depends on LLVM PDB symbol classes and `LinePrinter`; implementation is not shown here, so output format, traversal order, and filtering behavior are only visible through call sites in `llvm-pdbutil.cpp`.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyEnumDumper.cpp`
Implements pretty printing for `PDBSymbolTypeEnum`. It distinguishes modified aliases (`getUnmodifiedTypeId()!=0`) from full definitions, emits qualifiers (`const`/`volatile`/`unaligned`), suppresses full bodies under `opts::pretty::NoEnumDefs`, and prints non-default underlying types via `BuiltinDumper`. Dependencies are `LinePrinter`, `PDBSymbolData` child enumeration, and global pretty options from `llvm-pdbutil.h`; risk points are the hard-coded “default enum base is 4-byte `int`” assumption and silent omission when `getUnderlyingType()` fails.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyEnumDumper.h`
Small declaration-only wrapper around enum pretty-printing. `EnumDumper` inherits `PDBSymDumper`, stores a `LinePrinter&`, and exposes only `start(const PDBSymbolTypeEnum&)`. Integration is via `TypeDumper` and name-based pretty lookup in `llvm-pdbutil.cpp`.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyExternalSymbolDumper.cpp`
Prints external/public symbols from a `PDBSymbolExe`. `start()` enumerates `PDBSymbolPublicSymbol` children, and `dump()` filters by `Printer.IsSymbolExcluded`, then emits `public [VA] name` with colored address formatting. Depends on public-symbol enumeration and `format_hex`; notable limitation is that only virtual address and linkage name are shown, with no section/flags/details.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyExternalSymbolDumper.h`
Declaration for the public-symbol pretty dumper. The main integration points are `start(const PDBSymbolExe&)` and `dump(const PDBSymbolPublicSymbol&)`, making it usable both for bulk traversal and targeted symbol-by-name output. No policy lives here beyond storing `LinePrinter&`.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyFunctionDumper.cpp`
Core pretty-printer for function types and concrete functions. It formats calling conventions, class scopes, pointer/reference-to-function syntax, argument lists, qualifiers, virtual/pure-virtual markers, and function extent metadata (`[start+prologue - end-epilogue | sizeof=...]`) using `PDBSymbolFuncDebugStart/End`, `CPURegister`, and nested type dumping. Dependencies include many PDB type classes plus `BuiltinDumper`; risks are syntax edge cases around member function pointers/references, implicit calling-convention suppression rules, and multiple places where missing type/signature data degrade to partial output rather than explicit diagnostics.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyFunctionDumper.h`
Defines the public API for function formatting. The important symbol is `enum class PointerType { None, Pointer, Reference }`, used to reuse the same printer for plain functions and function-pointer/reference types; overrides cover arrays, builtin, enum, function-arg shims, pointers, typedefs, and UDTs. Used by `TypeDumper`, `TypedefDumper`, `VariableDumper`, and direct pretty symbol dumping.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyTypeDumper.cpp`
Top-level pretty type traversal for `PDBSymbolExe`. It groups output by type category under option gates (`Enums`, `Funcsigs`, `Typedefs`, `Arrays`, `Pointers`, `VTShapes`, `Classes`), filters exclusions via `LinePrinter`, and handles class-layout sorting/filtering with `ClassLayout`, padding thresholds, and `opts::pretty::ClassOrder`. Important helpers are `filterAndSortClassDefs`, `dumpSymbolCategory`, and `printClassDecl`; risks include potentially expensive full precomputation for large type sets, duplicate filtering logic split between generic and class-specific paths, and division by `getSize()` in padding-percentage comparators without visible zero-size guarding.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyTypeDumper.h`
Declares the master type dumper used for pretty `---TYPES---` output. It exposes `start(const PDBSymbolExe&)`, category-specific `dump()` overrides, and `dumpClassLayout(const ClassLayout&)` for either declaration-only or full class-definition rendering. Integration hinges on `LinePrinter` plus downstream helpers like `EnumDumper`, `FunctionDumper`, and `ClassDefinitionDumper`.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyTypedefDumper.cpp`
Formats `typedef` declarations by resolving the target type ID through the session and then recursively printing arrays, builtins, enums, function signatures, pointers, or UDTs. It shares rendering helpers with `BuiltinDumper`, `FunctionDumper`, and `TypeDumper`, and adds pointer qualifiers plus `__restrict`. Risks are partial output when `getSymbolById(TargetId)` fails and a simplification that always prints UDT targets as `class`, regardless of original UDT kind.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyTypedefDumper.h`
Declaration-only typedef pretty-printer. `start(const PDBSymbolTypeTypedef&)` is the entry point, with overrides for target-type categories needed to reconstruct a C/C++-like typedef spelling. Consumed by name-based lookup and `TypeDumper`.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyVariableDumper.cpp`
Prints data members, globals, constants, `vfptr`, and `vbptr`-style entries with location-aware formatting. `start(const PDBSymbolData&, uint32_t Offset)` switches on `PDB_LocType` to emit virtual address, `this`-relative offsets, bitfields, or literal constants, while recursive `dump`/`dumpRight` methods reconstruct pointer/function/array declarator syntax around a variable name. Dependencies are broad PDB type support and `opts::pretty::ExcludeCompilerGenerated`; risks include using `VarType->getRawSymbol().getLength()` without a null check, the “hack” for function-pointer calling conventions, and limited handling for unsupported location types.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyVariableDumper.h`
Declares the variable/data pretty-printer. Notable APIs are overloaded `start()` for `PDBSymbolData` and `PDBSymbolTypeVTable`, `startVbptr()`, and right-side declarator callbacks for arrays/function signatures/pointers. This class is the main bridge between raw PDB type trees and C/C++-style field/global spellings.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/StreamUtil.cpp`
Maps raw stream indices in a native `PDBFile` to semantic labels. `discoverStreamPurposes()` probes DBI/TPI/IPI/Info streams, records module and named-stream ownership, then fills a `SmallVector<StreamInfo>` by matching well-known special streams, hash streams, debug streams, module streams, and fallback `???` streams; missing-stream errors are explicitly consumed at the end. Dependencies are native PDB stream APIs and constants like `StreamPDB`/`DbgHeaderType`; study note: stream classification is entirely heuristic by index relationships, so conflicts or future stream kinds would need updates here.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/StreamUtil.h`
Defines the stream-classification data model. `StreamPurpose` enumerates known roles, while `StreamInfo` stores stream index, short name, optional module index, and derived `getLongName()` formatting for named/module streams. Integration is downstream reporting code that needs stable human-readable stream labels without understanding native PDB layout internals.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/TypeReferenceTracker.cpp`
Computes the transitive set of type/index records referenced by symbol records in object or PDB inputs. `mark()` seeds the graph from module symbol subsections and global symbols, `addReferencedTypes()` decodes raw `TypeIndex` slices from discovered reference metadata, and `markReferencedTypes()` walks a worklist through `LazyRandomTypeCollection`, optionally resolving forward declarations to full TPI records via `TpiStream::findFullDeclForForwardRef`. Dependencies are CodeView symbol/type discovery helpers and native input abstractions; risks are several explicit `FIXME`s around unchecked discovery failure, truncated/OOB slices, unreported missing records, and no ID-root walk.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/TypeReferenceTracker.h`
Declares the transitive type-reference tracker used for stats-style analysis. Important state is split `BitVector`s for type and ID records, a `(TiRefKind, TypeIndex)` worklist, and `isTypeReferenced(TypeIndex)` for query-time checks. The interface is intentionally narrow: construct with `InputFile`, call `mark()`, then test membership.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/YAMLOutputStyle.cpp`
Implements PDB-to-YAML serialization for multiple native streams and module contents. `dump()` orchestrates optional sections based on `opts::pdb2yaml::*`, `dumpDbiStream()` serializes module info/files/subsections/symbols plus section headers, and TPI/IPI/publics are converted through `CodeViewYAML` adapters. Dependencies are native PDB readers, YAML model types in `PdbYaml.h`, and CodeView subsection/symbol converters; risks are high memory/output volume for full dumps, repeated string-table loading in DBI module processing, and “best effort” behavior only for some optional streams.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/YAMLOutputStyle.h`
Declaration for the YAML output backend. It inherits `OutputStyle`, owns a `yaml::Output` and `yaml::PdbObject`, and exposes a single `dump()` entry plus private per-stream helpers. It is selected by the `pdb2yaml` subcommand in the main tool.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/llvm-pdbutil.cpp`
Main driver for `llvm-pdbutil`: defines all subcommands (`dump`, `bytes`, `diadump`, `pretty`, `yaml2pdb`, `pdb2yaml`, `merge`, `explain`, `export`) and their `cl::opt`/`cl::list` flags, then dispatches to helpers like `dumpPretty`, `yamlToPdb`, `pdb2Yaml`, `mergePdbs`, and `exportStream`. Important integration logic includes option implication/normalization (`RawAll`, `pretty::All`, `pdb2yaml::All`), filter propagation into `opts::Filters`, COM initialization, pretty output composition with all dumper classes, YAML-to-PDB reconstruction with native builders, and utility parsing such as `parseRange`/`simplifyChunkList`. Risks/study notes: this file centralizes policy and wiring, so duplicated propagation (`ExcludeTypes` appended twice), option-coupling bugs, and error-path inconsistency can have broad user-visible effects.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/llvm-pdbutil.h`
Shared declarations for command-line option namespaces and a few cross-file helpers. It defines enums such as `ModuleSubsection`, `pretty::ClassDefinitionFormat`, `ClassSortMode`, `SymbolSortMode`, `SymLevel`, `bytes::NumberRange`, and `explain::InputFileType`, plus extern declarations for all cross-TU `cl::opt`/`cl::list` variables and helper prototypes like `getTypeLength()`. Integration role is purely structural: this header is the common contract between the monolithic driver and supporting output/dumper implementations.

## `sources/llvm-project/llvm/tools/llvm-profdata/CMakeLists.txt`
Build script for the separate `llvm-profdata` tool, not `llvm-pdbutil`. It links LLVM components `Core`, `Object`, `ProfileData`, `Support`, builds from `llvm-profdata.cpp`, depends on generated intrinsics, and adds private links to `LLVMDebuginfod` and `LLVMHTTP`. Study note: this is ABI/build relevant only; no behavioral source is shown here.
