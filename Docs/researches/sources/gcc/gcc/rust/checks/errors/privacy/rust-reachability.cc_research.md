# Research: sources/gcc/gcc/rust/checks/errors/privacy/rust-reachability.cc

## Purpose
This file computes reachability information for visible HIR items. It marks items, selected nested members, and trait bounds as reachable or unreachable based on enclosing visibility.

## Important APIs/Data Structures
- `maybe_get_vis_item(...)` filters crate/module children to visible items.
- `ReachabilityVisitor::get_reachability_level(...)` derives a starting level from `HIR::Visibility`.
- `visit_generic_predicates(...)` marks trait bounds referenced by generic params.
- `PrivacyContext` stores the resulting `ReachLevel` values.

## Control Flow
- For each visited item, the visitor computes reachability from visibility and combines it with any prior value through `ctx.update_reachability`.
- Modules recurse into visible children.
- Structs/enums additionally mark public fields or variant members reachable under the current item reachability.
- Generic parameters are inspected only when the enclosing item is reachable.

## Dependencies
- Depends on HIR item/type-check APIs and `rust-tyty.h`.
- Uses resolved `TyTy::ParamType` bounds through `TypeCheckContext`.

## Integration Points
- Invoked by `rust-privacy-check.cc` after privacy reporting.
- The resulting `PrivacyContext` can support later export/reachability-based analysis, although that use is not shown in this subset.

## Risks
- The file comments note that rustc uses a fixed-point embargo visitor, while this implementation is single-pass and may be incomplete.
- Several node kinds are left unimplemented or shallow, including tuple structs, extern blocks, and block-level exploration.
- Type alias visitation computes reachability but does not store the alias mapping back into the context.

## Test/Build Signals
- No dedicated tests are visible here.
- Reachability-sensitive privacy regressions and the selftest-backed `PrivacyContext` are the main supporting signals.
