# Research: sources/gcc/libffi/merge.sh

## Purpose
This maintenance script refreshes the vendored libffi subtree from upstream Git. It is repository-management glue for synchronizing GCC's embedded copy, not part of the compiled library.

## Important APIs/Data Structures
Its key helpers are `fatal`, `get_upstream`, and `get_current_rev`. Important state is the selected `commit`, the temporary `upstream/` clone, and the `MERGE` file that records the exact upstream revision imported.

## Control Flow
The script verifies it is run from a directory named `libffi`, clones upstream libffi, checks out the requested commit or branch tip, and captures the resolved revision. It then deletes a list of files GCC does not keep from upstream, copies the remaining tree over the local checkout, removes the temporary clone, and rewrites `MERGE` with the imported revision.

## Dependencies
It depends on `git`, `pushd/popd`, `cp`, `rm`, and a network-accessible GitHub repository. The file list it prunes also depends on upstream libffi repository conventions remaining recognizable.

## Integration Points
This script is the maintenance bridge between upstream libffi and GCC's vendored source tree. The source files in this work item are exactly the kinds of files it refreshes, minus a curated exclusion list.

## Risks
It is intentionally destructive inside the local libffi subtree and does not preserve local edits. Because the exclusion list is hard-coded, upstream file-layout changes can either leave unwanted files behind or delete files GCC still expects.

## Test/Build Signals
A successful run leaves a fresh `MERGE` file with the resolved upstream commit and a source tree that still configures and builds. The strongest validation is a subsequent clean configure/build of libffi after the merge.
