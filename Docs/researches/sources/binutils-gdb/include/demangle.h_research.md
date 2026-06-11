# Research: sources/binutils-gdb/include/demangle.h

Source group: `group-000479-709279ccb789`
Grouped report: `Docs/researches/groups/group-000479-709279ccb789_research.md`

## `sources/binutils-gdb/include/demangle.h`
- Purpose: public interface to libiberty demanglers, including option flags, style selection, language-specific entry points, constructor/destructor queries, and the GNU v3 demangle-component tree API.
- Important symbols/configuration: `DMGL_*` option bits and `DEMANGLE_RECURSION_LIMIT`; global `current_demangling_style` and `demangling_styles`; style-name strings; main APIs `cplus_demangle`, `cplus_demangle_v3`, Java/Ada/D/Rust variants; ctor/dtor kind enums and probes; large `demangle_component_type` enum and `demangle_component` AST node.
- Dependencies: includes `libiberty.h`; uses C linkage guards and callback typedef `demangle_callbackref`.
- Integration role: shared frontend used by binutils/GDB-like tools to turn mangled symbols into human-readable names, and by advanced clients to parse/build/print demangle trees directly.
- Risks: `cplus_demangle_set_style` mutates global state and is explicitly not thread-friendly; disabling recursion limit can exhaust stack; component-tree API requires caller-managed memory and correct node typing.
- Study notes: there are really two APIs here: simple string demangling and structured AST-based demangling. The AST half is valuable for canonicalization or custom pretty-printing, but carries much stricter invariants.
