# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_pipe.c

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_pipe.c`
- Purpose: hardware source-pipe allocation/release and descriptor construction for planes.
- Important symbols: `mdp5_pipe_assign()` selects free SSPPs based on caps, old/new state visibility, cursor-only constraints, optional right-pipe pairing, and SMP block allocation; `mdp5_pipe_release()` frees ownership and SMP; `mdp5_pipe_init()` creates immutable pipe descriptors.
- Dependencies: global atomic state, plane type, SMP allocator, pipe capability bits from `mdp_kms.h`.
- Integration role: core resource allocator used by plane atomic-check to bind DRM planes to physical fetch pipes.
- Risks: right-pipe pairing is derived by searching later pipes with identical caps and higher priority ordering, which is heuristic rather than explicit topology; allocator blocks immediate reuse of pipes released in the same update because old state is still considered live.
- Study notes: SMP allocation is mutually exclusive with dual-pipe assignment (`WARN_ON(r_hwpipe)`); best-fit scoring minimizes extra capability bits, which helps keep more capable pipes available.
