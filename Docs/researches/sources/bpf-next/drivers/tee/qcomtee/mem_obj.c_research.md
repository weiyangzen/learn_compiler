# Research: sources/bpf-next/drivers/tee/qcomtee/mem_obj.c

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/qcomtee/mem_obj.c`
- Purpose/integration: Wraps `tee_shm` handles as QCOMTEE callback objects so QTEE can request privileged mapping through the primordial object.
- Key symbols/risks/study notes: `struct qcomtee_mem_object` stores `tee_shm`, `paddr`, and `size`; `qcomtee_memobj_param_to_object()` resolves an OBJREF ID to a `tee_shm` and builds a callback object; `qcomtee_mem_object_map()` reuses the object as the returned mapping object and reports RW permissions. Security-relevant note from comments: mapping is intentionally only exposed via the primordial object to prevent user-crafted fake physical mappings.
