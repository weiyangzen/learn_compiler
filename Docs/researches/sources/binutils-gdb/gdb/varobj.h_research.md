# Research: sources/binutils-gdb/gdb/varobj.h

Source group: `group-000402-ecbd967ea8dc`
Grouped report: `Docs/researches/groups/group-000402-ecbd967ea8dc_research.md`

## `sources/binutils-gdb/gdb/varobj.h`
- Purpose: public interface and data model for GDB variable objects.
- Important types: `varobj_display_formats`, `varobj_type`, `varobj_scope_status`, `varobj_update_result`, and `varobj` itself. `varobj` stores expression/name/path, object name, type/value, child vector, root pointer, display format, frozen/update flags, requested child range, and dynamic extension pointer.
- Language abstraction: `lang_varobj_ops` defines the per-language contract for child count/naming, path expression synthesis, child value/type lookup, textual formatting, changeability, mutation detection, and path-expression suitability. Visible backends are `c_varobj_ops`, `cplus_varobj_ops`, and `ada_varobj_ops`.
- API surface: creation/deletion, lookup, formatting/value access, child listing and range control, updating, editability, visualizer control, type/path helpers, and utility functions like `all_root_varobjs` and `varobj_restrict_range`.
- Integration role: this header is the bridge between MI/front-end varobj operations, language-specific implementations, and the core implementation in `varobj.c`.
- Risks/study notes: invariants matter more than the structure suggests, especially “changeable values are either null or non-lazy” and fake-child detection via `CPLUS_FAKE_CHILD`; `newobj` in `varobj_update_result` is ownership-sensitive and documented as caller-freed.
