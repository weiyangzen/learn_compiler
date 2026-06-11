# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dmub_hw_lock_mgr.h

Source group: `group-001392-ec595458a84a`
Grouped report: `Docs/researches/groups/group-001392-ec595458a84a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dmub_hw_lock_mgr.h`
Purpose: declares the HW lock manager command helpers and public policy predicates. Dependencies are `dc_dmub_srv.h` and `core_types.h` for DMUB command and DC object definitions. Integration role: shared interface for code that needs to decide between DMUB inbox0/inbox1 lock paths or emit a lock/unlock command. Study note: the doc comments are useful because they distinguish inbox0 interlock semantics from inbox1 ownership semantics, which is not obvious from function names alone.
