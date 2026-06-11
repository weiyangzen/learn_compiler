# Research: sources/babeltrace/src/cpp-common/bt2/component-class.hpp

Source group: `group-000012-b1f593924c86`
Grouped report: `Docs/researches/groups/group-000012-b1f593924c86_research.md`

## `sources/babeltrace/src/cpp-common/bt2/component-class.hpp`
- Purpose: thin borrowed/shared wrappers for libbabeltrace2 component class objects, with generic and source/filter/sink-specific views.
- Important symbols: `ComponentClassType`, `CommonComponentClass`, `CommonSourceComponentClass`, `CommonFilterComponentClass`, `CommonSinkComponentClass`, and `Shared` aliases backed by `SharedObject`.
- Dependencies: uses `BorrowedObject`, `SharedObject`, `CStringView`, and the `bt_component_class_*` C API.
- Integration role: provides the stable wrapper types used by graph construction, error reporting, and component-class creation code. The specific wrappers mostly add typed ref management and conversions back to the generic `ComponentClass`.
- Risks: these are borrowed wrappers by default, so lifetime safety depends on the underlying lib object unless callers promote to `shared()`. Most operations are simple casts through the C API, so mistakes here would affect many higher-level wrappers.
- Study notes: the file is mostly type plumbing. The generic class exposes introspection (`isSource()`, `name()`, `description()`, `help()`), while the specific classes are mostly typed entry points.
