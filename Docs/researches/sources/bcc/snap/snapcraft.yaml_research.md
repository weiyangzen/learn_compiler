# Research: sources/bcc/snap/snapcraft.yaml

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/snap/snapcraft.yaml`
Snap packaging manifest for `bcc` under `core18` with `strict` confinement and tracing-related plugs. The `bcc` part builds via CMake, rewrites Python shebangs to `env python3`, and synthesizes the snap version from latest git tag, commit count, date, and commit SHA; `stage` brings runtime Python/libs, and `wrapper` dumps launcher assets from `snap/local`. The massive `apps:` section exposes many BCC tools through a common `bcc-wrapper`, defining the snap’s CLI surface. Risks are pinned old toolchain/runtime packages (`llvm-4.0`, Python 3.6 paths, `core18`), huge maintenance burden in the app list, and tight dependence on wrapper behavior not shown here.
