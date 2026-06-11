## `sources/llvm-project/llvm/lib/MC/MCSFrame.cpp`
- Purpose: lowers `MCDwarfFrameInfo` into `.sframe` data; `SFrameFRE` models one row (CFA/FP/RA offsets plus `FREInfo`), `SFrameFDE` models one function descriptor plus its row list, and `SFrameEmitterImpl` precomputes counts/offsets before emission because header/FDE fields depend on final layout.
- Integration/risk/study notes: depends on `MCObjectStreamer`, `MCContext`, DWARF CFI parsing, and `BinaryFormat/SFrame`; only AArch64 and AMD64 ABIs are hardcoded here, only CFA/FP/RA state is tracked, unsafe `.cfi_escape`, non-default RA columns, unsupported CFA bases, or incomplete remember/restore state cause warnings and the whole function’s SFrame info to be dropped; `encodeFuncOffset` is the relax-time bridge that picks `Addr1/2/4` and then encodes FRE PC deltas with target endianness.

## `sources/llvm-project/llvm/lib/MC/MCSPIRVStreamer.cpp`
- Purpose: trivial factory for SPIR-V object output; `createSPIRVStreamer` constructs `MCSPIRVStreamer` from `MCAsmBackend`, `MCObjectWriter`, and `MCCodeEmitter`.
- Integration/risk/study notes: this file has no policy logic; it is just the target-streamer creation hook used by the MC layer when selecting SPIR-V object emission.

## `sources/llvm-project/llvm/lib/MC/MCSchedule.cpp`
- Purpose: defines default scheduling behavior in `MCSchedModel`, including static `Default`, latency computation from write-latency tables, reciprocal throughput from proc resources or itineraries, bypass/forwarding helpers, and hidden global scaling of reservation-station buffer sizes.
- Integration/risk/study notes: depends on `MCSubtargetInfo`, `MCInstrInfo`, itinerary data, and `cl::opt`; variant sched classes are resolved through `resolveVariantSchedClass` and fall through to `llvm_unreachable` if unresolved, while `getResourceBufferSize` preserves special sizes `-1/0/1` and truncates scaled results toward zero, so the hidden CLI flag can globally perturb performance modeling without changing target tables.

## `sources/llvm-project/llvm/lib/MC/MCSection.cpp`
- Purpose: implements core section/fragment storage mechanics; `MCSection` owns shared content/fixup buffers, lazily creates end symbols, and debug-dumps fragments, while `MCFragment` manages variable contents and fixup slices via indices into section-owned storage.
- Integration/risk/study notes: `moveFixupsToEnd`, `appendFixups`, `insertRelocFixups`, and `setVarFixups` are low-level layout helpers relied on by assemblers/object streamers; important constraints are the `<256` variable-fixup limit, offset rebasing for variable tails, and the fact that storage relocation is index-based, so correctness depends on preserving these start/end spans.

## `sources/llvm-project/llvm/lib/MC/MCSectionMachO.cpp`
- Purpose: provides Mach-O section metadata and parsing/printing; descriptor tables map section types/attributes to assembler spellings, `MCSectionMachO` stores the 16-byte segment name and flags, `printSwitchToSection` emits Darwin `.section` directives, and `ParseSectionSpecifier` parses user text into segment/section/type/attrs/stub-size fields.
- Integration/risk/study notes: depends on `MachO` enums, `MCAsmInfoDarwin`, and `SectionKind`; parser enforces Mach-O-specific constraints such as 16-byte section names and `symbol_stubs` requiring a stub size, while `allocAtoms`/`getAtom`/`setAtom` support per-fragment atom tracking; unknown/unnamed type/attribute cases are mostly assertion- or error-driven rather than recoverable.

## `sources/llvm-project/llvm/lib/MC/MCStreamer.cpp`
- Purpose: central MC streaming abstraction; owns section stack, current fragment, DWARF/CodeView/WinEH state, raw data emission helpers, symbol/section changes, expression visitation, and directive-to-IR translation for `.cfi_*`, `.cv_*`, `.seh_*`, Mach-O version load commands, and generic object-streaming hooks.
- Integration/risk/study notes: most methods are default no-ops or validation stubs meant for subclass override, while this base class still performs key bookkeeping such as building `MCDwarfFrameInfo`, `WinEH::FrameInfo`, section begin/end symbols, and used-expression traversal; notable risks are late errors for unfinished frames, many target-specific `unreachable`/empty hooks, and behavior that depends on object-format conventions such as Mach-O begin labels or COFF unwind companion sections.

## `sources/llvm-project/llvm/lib/MC/MCSubtargetInfo.cpp`
- Purpose: computes and mutates subtarget feature state from CPU/tune CPU/feature strings; helpers `Find`, `SetImpliedBits`, `ClearImpliedBits`, and `ApplyFeatureFlag` maintain transitive feature implications, while `InitMCProcessorInfo` also selects the scheduling model.
- Integration/risk/study notes: depends on sorted `ProcNames`, `ProcDesc`, and `ProcFeatures` tables plus scheduling/itinerary data; help text is emitted once via stderr, unrecognized CPUs/features are usually ignored with diagnostics rather than hard failure, and several cache/prefetch query methods are intentional defaults for target overrides.

## `sources/llvm-project/llvm/lib/MC/MCSymbol.cpp`
- Purpose: implements the compact base symbol type; custom arena `operator new` optionally coallocates name storage, `setVariableValue` converts symbols into equated expressions, `print` handles quoted/unquoted rendering, and `AbsolutePseudoFragment` is backed by a sentinel fragment.
- Integration/risk/study notes: memory footprint is explicitly guarded by `static_assert(sizeof(MCSymbol) <= 24)`, showing this is on a hot allocation path; `isRangeRelaxable` walks fragment links to detect linker-relaxable ranges for DWARF optimization, so fragment linkage must remain intact.

## `sources/llvm-project/llvm/lib/MC/MCSymbolELF.cpp`
- Purpose: packs ELF symbol metadata into `Flags`; setters/getters encode binding, type, visibility, `st_other`, signature, weakref, explicit-binding-set, and memtag bits with small custom bitfields.
- Integration/risk/study notes: depends on ELF constants and is the ELF-specific backend state behind generic symbol operations; unsupported enum inputs go through `llvm_unreachable`, `getBinding()` has backend policy defaults when binding was never set, and the compressed bit layout is ABI-sensitive implementation detail worth tracing before extending.

## `sources/llvm-project/llvm/lib/MC/MCSymbolGOFF.cpp`
- Purpose: maps generic `MCSymbolAttr` values onto GOFF symbol properties such as indirection, code/data kind, OS/XP linkage, external/weak, and hidden state.
- Integration/risk/study notes: many attributes are explicitly unsupported and return `false`, so caller-side behavior matters; weak forms are normalized to external+weak, making this file the policy bridge from target-independent symbol attributes to GOFF representation.

## `sources/llvm-project/llvm/lib/MC/MCSymbolXCOFF.cpp`
- Purpose: maintains the association between an XCOFF symbol and its represented csect via `getRepresentedCsect` and `setRepresentedCsect`.
- Integration/risk/study notes: correctness is enforced with assertions that the csect exists, is stable, and shares the same symbol-table name; this is thin but important identity glue between symbol and section layers.

## `sources/llvm-project/llvm/lib/MC/MCTargetOptions.cpp`
- Purpose: defines default `MCTargetOptions` values and simple string accessors for ABI and assembly language names.
- Integration/risk/study notes: defaults here control backend behavior such as warning policy, DWARF64, compact unwind, and SFrame emission before any CLI/API overrides are applied, so this constructor is the baseline policy point.

## `sources/llvm-project/llvm/lib/MC/MCTargetOptionsCommandFlags.cpp`
- Purpose: exposes MC-related command-line flags through global accessors and initializes an `MCTargetOptions` object from them; `RegisterMCTargetOptionsFlags` binds static `cl::opt` instances to accessor-backed globals.
- Integration/risk/study notes: covers relaxation, DWARF version/format, unwind choices, SFrame (`-gsframe`), warning suppression, reloc behavior, x86 toggles, ABI selection, and secure-log path; accessors assert if registration never happened, so this file establishes singleton-like CLI plumbing shared across LLVM tools.

## `sources/llvm-project/llvm/lib/MC/MCValue.cpp`
- Purpose: provides diagnostic formatting for `MCValue`; absolute values print as constants, relocatable values print optional numeric specifier plus `SymA - SymB + const`.
- Integration/risk/study notes: this is debug/display code, not serialization logic; the specifier is deliberately target-agnostic and not guaranteed to be round-trippable assembler syntax.

## `sources/llvm-project/llvm/lib/MC/MCWasmObjectTargetWriter.cpp`
- Purpose: thin constructor/destructor anchor for `MCWasmObjectTargetWriter`, storing `Is64Bit` and `IsEmscripten`.
- Integration/risk/study notes: behavior lives elsewhere; this file mainly exists to pin the vtable and initialize persistent target-writer mode flags.

## `sources/llvm-project/llvm/lib/MC/MCWasmStreamer.cpp`
- Purpose: Wasm-specific `MCObjectStreamer` behavior; labels are upgraded to TLS when emitted in TLS segments, section changes register group/section-begin symbols with the assembler, symbol attributes are mapped onto `MCSymbolWasm`, and `finishImpl` emits frame data before final object completion.
- Integration/risk/study notes: depends on `MCSectionWasm`, `MCSymbolWasm`, and wasm segment flags; many generic attributes are unsupported, common/local-common symbols are rejected, and TLS-ness is inferred from the current section at label emission time, which is the key policy detail to remember.

## `sources/llvm-project/llvm/lib/MC/MCWin64EH.cpp`
- Purpose: emits Windows unwind metadata for x64, ARM64, and ARM; it defines helper encoders for unwind opcodes, runtime-function table entries, and xdata records, plus `MCUnwindV2EpilogTargetExpr` for x64 Unwind v2 epilog fixups.
- Integration/risk/study notes: tightly depends on `WinEH::FrameInfo` built by `MCStreamer`, `MCAssembler` for absolute-distance evaluation, COFF image-relative relocations, and `Win64EH` opcode enums; the ARM/ARM64 paths contain extensive canonicalization, packed-unwind detection, epilog/prolog sharing, large-function segmentation, and Windows-version-specific workarounds, with many assertion/error/fatal paths if function lengths, termination markers, or opcode patterns do not fit the supported encoding rules.
