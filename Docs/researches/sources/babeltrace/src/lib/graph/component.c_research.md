# Research: sources/babeltrace/src/lib/graph/component.c

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/component.c`
Core component lifecycle implementation: creates concrete components from classes, stores name/log level/user data, owns input/output port arrays and destroy listeners, dispatches class finalize and port-connected callbacks, and tears components down safely with recursion protection. Dependencies include concrete source/filter/sink allocators, graph/port/connection APIs, and the shared object system; integration-wise this is the central runtime object every graph component instance passes through. Risks/study notes: `initialized` gates whether user finalization runs after init failure, `add_port()` enforces graph configuration-time only mutation, and the visible uniqueness check appears to call `port_name_is_unique(component->output_ports, name)` even for input ports, which is a likely bug or at least a detail worth verifying in adjacent code/macros.
