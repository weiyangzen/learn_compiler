# Research: sources/gcc/gcc/config/riscv/riscv-subset.h

## Purpose
This header defines the RISC-V ISA subset data model and the public interface for parsing, storing, cloning, querying, and serializing architecture-extension lists. It is the main contract behind backend code that needs to reason about `-march` strings, implied extensions, extension conflicts, and function-specific ISA variants.

The file is intentionally declarative: it exposes the container and parsing API, while leaving implementation details to the corresponding `.cc` file.

## Important APIs And Data Structures
- `struct riscv_subset_t`
  - Represents one ISA subset/extension node.
  - Fields:
    - `std::string name`
    - `int major_version`
    - `int minor_version`
    - `riscv_subset_t *next`
    - `bool explicit_version_p`
    - `bool implied_p`
  - The linked-list shape shows that subset order is preserved and iteration is intended to be lightweight.
- `class riscv_subset_list`
  - Owns the parsed architecture description.
  - Core state:
    - `m_arch`: original arch string
    - `m_loc`: optional diagnostic location
    - `m_head` / `m_tail`: linked-list endpoints
    - `m_xlen`: parsed XLEN
    - `m_subset_num`: subset count
    - `m_allow_adding_dup`: parser mode knob for duplicate additions
  - Static state:
    - `parse_failed`: prevents duplicate parse diagnostics when parsing is attempted from multiple entry points.
  - Parsing helpers declared privately:
    - `parsing_subset_version`
    - `parse_base_ext`
    - `parse_single_std_ext`
    - `parse_single_multiletter_ext`
    - `parse_profiles`
    - `handle_implied_ext`
    - `check_implied_ext`
    - `handle_combine_ext`
    - `check_conflict_ext`
  - Public API:
    - `add(...)` overloads for explicit versioned or default extension insertion
    - `lookup(...)`
    - `to_string(bool)`
    - `xlen()`
    - `clone()`
    - static `parse(const char *, location_t *)`
    - `parse_single_ext(...)`
    - `match_score(...)`
    - `set_loc(...)`
    - `set_allow_adding_dup(...)`
    - `finalize()`
- Iterator support
  - Both mutable `iterator` and `const_iterator` are defined inline.
  - This allows backend code to range-walk the parsed subset list without exposing internal ownership details.

## Control Flow
The intended lifecycle exposed by the header is:

1. Parse an architecture string with `riscv_subset_list::parse`, optionally with a source `location_t` for diagnostics.
2. During parsing, the private helpers split work among base-extension decoding, single-letter extensions, multi-letter extensions, version parsing, profiles, implied-extension propagation, and conflict checks.
3. Callers can then inspect the parsed structure via `lookup`, iteration, `xlen`, `match_score`, or `to_string`.
4. Some clients build incremental variants by cloning an existing list, toggling duplicate-extension handling, parsing one extra extension with `parse_single_ext`, and then calling `finalize`.

Even from the header alone, `finalize()` is a key stage boundary: parsing and incremental mutation are separate from post-processing tasks like implied-extension closure and conflict validation.

## Dependencies
- Includes `riscv-feature-bits.h`, which signals that subset parsing is tied to a machine-readable feature-bit representation as well as textual ISA strings.
- Uses GCC location machinery through `location_t`.
- Exposes APIs that operate on `gcc_options` and `cl_target_option`, tying the subset model directly to option-setting code.
- Uses standard C++ strings for subset names and serialization.

## Integration Points
- `riscv_cmdline_subset_list()` exposes the parsed command-line architecture as a shared backend object.
- `riscv_set_arch_by_subset_list(...)` applies a parsed subset list into a `gcc_options` structure, making this header part of option materialization as well as parsing.
- `riscv_minimal_hwprobe_feature_bits(...)` suggests integration with runtime or platform capability probing, translating textual requirements into feature-bit masks.
- `riscv_ext_is_subset(...)` connects this model to target-option comparison logic, such as validating whether one function-specific target configuration is contained within another.
- Files such as `riscv-target-attr.cc` depend on this interface to parse `target("arch=...")` and extension-delta attributes.

## Risks
- The linked-list representation is simple, but it makes uniqueness, ordering, and duplicate-handling policy critical. The presence of `m_allow_adding_dup` and `parse_failed` suggests that misuse can lead to confusing repeated diagnostics or duplicate-extension states if clients skip `finalize`.
- Because version numbers and implied extensions are explicit parts of the model, bugs are likely to be semantic rather than syntactic: accepting the wrong version, failing to add an implied extension, or not flagging a conflict would misconfigure code generation.
- Diagnostics are location-aware but optional. Callers that pass a null location suppress errors, which is useful for probes but can obscure failures if used accidentally.
- The interface exposes raw pointers (`riscv_subset_t *`, `riscv_subset_list *`), so ownership discipline matters. Callers must understand when parsing/cloning allocates and when destruction is required.

## Test/Build Signals
- The header itself has no executable tests, but it exposes the main seams that implementation tests would exercise: full parse, incremental parse, serialization, cloning, matching, implied-extension closure, and conflict detection.
- Presence of `RISCV_DONT_CARE_VERSION` indicates version-aware lookup paths that should be tested both with exact-version and wildcard matching.
- The API shape suggests bootstrap/build sensitivity: many other backend files can compile only if this header stays stable, because it exports both parsing entry points and option-application functions used by attribute processing and target setup.
