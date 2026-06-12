# Research: sources/distcc/bench/Project.py

## Purpose
`Project.py` defines benchmarkable source packages and the shared registry of projects that `benchmark.py` can build.

## Important APIs/Data Structures
- Global `trees` dictionary is the project registry keyed by project name.
- `Project` fields capture download URL, archive name, checksum, unpack/build directories, configure/build commands, and include-server tuning args.
- Methods `register`, `download`, `did_download`, `md5check`, and `pre_actions` expose the benchmark lifecycle.

## Control Flow
The constructor normalizes defaults from the URL and archive naming conventions, then stores build metadata. `register` inserts the project into `trees`. `download` lazily fetches a source archive into `download/` using `wget --continue`, then moves it into `packages/`. `pre_actions` runs the project-scoped setup phases based on the chosen action list, notably download and checksum verification.

## Dependencies
- `buildutil.make_dir` and `buildutil.run_cmd`.
- Standard modules `re`, `os`, `sys`, `time`.
- External `wget`, `mv`, and `md5sum`.

## Integration Points
- `ProjectDefs.py` instantiates and registers concrete projects.
- `benchmark.py` and `Build.py` consume the registry and per-project commands.
- The `include_server_args` field feeds directly into benchmark build invocations.

## Risks
- Assumes legacy tools like `wget` and `md5sum` are available.
- Naming heuristics for unpacked directories can be wrong for unusual archives.
- Network-hosted benchmark sources can disappear, move, or change checksums.

## Test/Build Signals
The main signals are existence of package archives, successful checksum validation, and successful handoff into `Build.configure` and `Build.build`. No dedicated tests are present in this file.
