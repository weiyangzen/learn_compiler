# Research: sources/bpftrace/src/attached_probe.h

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/attached_probe.h`
- Purpose: public interface for attached-probe abstraction and attach errors.
- Important symbols: `is_return_type`, `progtype`, `progtypeName`, `AttachError`, `AttachedProbe` base class with static `make()`, `link_fd()`, `probe_count()`, `probe()`.
- Dependencies: probe metadata, `BpfProgram`, feature/config result plumbing.
- Integration role: hides probe-type-specific attachment behind one runtime interface.
- Risks: `link_fd()` default `-1` means not every attachment model exposes a persistent fd; callers must not assume one exists.
