# Research: sources/gcc/gcc/config/arc/arc-cpus.def

## Purpose
This `.def` file enumerates named ARC CPU configurations accepted by `-mcpu=`. Each row binds a CPU name to a base architecture, a specific feature mask, extra hardware metadata, and a tuning profile.

## Important APIs/Data Structures
- Uses the `ARC_CPU(NAME, ARCH, FLAGS, EXTRA, TUNE)` X-macro contract.
- Defines CPU families across EM, HS, 6xx, and 700 series, including variants like `hs38_linux`, `hs4xd`, and `quarkse_em`.
- `FLAGS` encode CPU-specific enabled hardware options.
- `EXTRA` carries out-of-band traits such as `LPCOUNT_16`.
- `TUNE` links the CPU entry to an `arc_tune_attr` scheduling/heuristic choice.

## Control Flow
- The file is included multiple times under different macro definitions.
- `arc-opts.h` turns it into the `enum processor_type`.
- `arc-arch.h` turns it into the `arc_cpu_types[]` table.
- Other build tooling is expected to regenerate multilib and option tables when this list changes.

## Dependencies
- References architecture identifiers from `arc-arches.def` and feature bits from `arc-options.def`.
- Comments document an explicit maintenance dependency: after updates, `make arc-cpus` should refresh `t-multilib` and `arc-tables.opt`.

## Integration Points
- This is the authoritative mapping from `-mcpu` names to backend feature/tuning defaults.
- Multilib generation and option-table generation consume the same data, so this file influences both compiler behavior and build-system outputs.

## Risks
- Drift between this file and regenerated outputs can leave the repository in a partially updated state where parsing, multilibs, and backend defaults disagree.
- Entries like `hs38_linux` bake in OS-biased feature selections; changing them can affect ABI expectations for downstream toolchains.
- Because names are user-facing command-line values, compatibility considerations are strong.

## Test/Build Signals
- The comment-mandated `make arc-cpus` regeneration step is the clearest build signal associated with edits here.
- Driver tests for accepted `-mcpu=` names and backend tests for the resulting feature defaults are the main validation path.
