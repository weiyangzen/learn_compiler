# Research: sources/bpf-next/drivers/md/md-cluster.h

Source group: `group-002093-c94e980112c2`
Grouped report: `Docs/researches/groups/group-002093-c94e980112c2_research.md`

## `sources/bpf-next/drivers/md/md-cluster.h`
- Purpose: public interface for clustered-MD operations.
- Important symbols:
  - `struct md_cluster_operations`: callbacks for join/leave, resync coordination, metadata update serialization, disk add/remove, bitmap gathering/resizing, and capacity update.
  - External hooks: `md_setup_cluster()`, `md_cluster_stop()`, `md_reload_sb()`.
- Dependencies:
  - Only includes `md.h`; this is a narrow contract header.
- Integration role:
  - Used by bitmap code and MD core to call cluster-specific behavior through `mddev->cluster_ops`.
  - Keeps cluster functionality pluggable as an MD submodule.
- Risks:
  - The API exposes many ordering-sensitive operations without enforcing sequencing in the type system.
  - Callers must understand which operations require locks or quiesced array state.
- Study notes:
  - Read this header alongside `cluster_ops` initialization in `md-cluster.c`; it is the quickest map of the cluster feature surface.
