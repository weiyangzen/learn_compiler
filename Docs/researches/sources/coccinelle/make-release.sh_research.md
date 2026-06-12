# Research: sources/coccinelle/make-release.sh

## Purpose
This shell script automates a Coccinelle release workflow: version stamping, optional tagging, documentation build, binary/source tarball assembly, and optional website staging.

## Important APIs/Data Structures
- Input: release version number.
- Derived paths: `PACKAGE`, `WORKING_DIRECTORY`, `WEBBASE`, `WEBSITE`.
- Produced artifacts: source tarball, native binary tarball, bytecode binary tarball.
- Uses commands such as `git`, `./autogen`, `./configure`, `make`, `tar`, and `cp`.

## Control Flow
The script validates the version argument, computes working paths, prints operator guidance, creates a temporary workspace, writes the version file, regenerates configure artifacts, commits/tags if needed, builds docs, assembles a native binary package, cleans, assembles a bytecode package, cleans again, assembles the source package, and optionally copies tarballs to a website checkout.

## Dependencies
It depends on a Git checkout, autotools, OCaml toolchain outputs, documentation build support, and an optional website repository. It also assumes Linux-like filesystem layout and write access to `/tmp`.

## Integration Points
The script packages outputs produced by the standard build system and includes OCaml interface artifacts from `ocaml/`. It aligns with `install.txt` by producing both optimized and bytecode deliverables.

## Risks
It mutates the repository by writing `version`, committing, and creating tags. It assumes the temporary working directory does not exist and uses broad `cp -r *`, which can accidentally include unwanted files if the tree contains unexpected artifacts.

## Test/Build Signals
A successful run is a strong release-build signal because it exercises docs, native build, bytecode build, and packaging. Its failure modes also reveal missing dependencies that ordinary developer builds might not hit.
