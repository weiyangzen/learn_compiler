# Research: sources/gcc/gcc/rust/checks/lints/rust-lint-marklive-base.h

## Purpose
Provides a tiny shared base class for liveness/dead-code HIR visitors so they all inherit both the `HIRFullVisitorBase` interface and a cached `Analysis::Mappings` reference.

## Important APIs/data structures
- `class MarkLiveBase : public HIR::HIRFullVisitorBase`.
- Protected constructor initializes `mappings` via `Analysis::Mappings::get()`.
- Protected member `Analysis::Mappings &mappings` is the only shared state.

## Control flow
There is no algorithm here; the file only standardizes construction and member availability for derived liveness passes such as entry-point discovery, mark-live traversal, and dead-code scanning.

## Dependencies
- `rust-hir-visitor.h` for the visitor base class.
- `rust-hir-map.h` for the mappings side table.

## Integration points
- Used as the common base for `FindEntryPoint`, `MarkLive`, and `ScanDeadcode`.
- Centralizes access to `Analysis::Mappings`, reducing repeated boilerplate in lint passes.

## Risks
- The class duplicates a `mappings` member that some derived classes also declare again, which can shadow the base member and create confusion.
- Very thin abstraction; if derived passes need more shared state later, this header may expand or become inconsistent.

## Test/build signals
- Build success here mostly means the HIR visitor and mappings interfaces remain compatible across all dead-code lint passes.
