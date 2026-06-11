# Research: sources/bpftrace/tests/utils.cpp

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/bpftrace/tests/utils.cpp`
Purpose: broad regression suite for utility helpers spanning string splitting, wildcard matching, binary path resolution, path normalization, cgroup discovery, kernel config parsing, env handling, PATH lookup, process lookup, numeric helpers, similarity heuristics, GFP flag formatting, and suffix-aware path matching. The file also contains local helpers like `with_env()`, `symlink_test_binary()`, and `get_working_path()` to isolate filesystem/environment side effects.

Dependencies: many utility headers under `util/` and `symbols/`, POSIX filesystem/syscall APIs, `std::filesystem`, and gtest/gmock. Integration role: protects low-level behavior relied on across CLI, probe resolution, runtime environment inspection, and formatting layers.

Risks/study notes: several tests are environment-dependent or “hacky” by comment, especially `find_near_self`, real cgroup hierarchy checks, and filesystem permissions/executability behavior. `with_env()` is worth studying because it explicitly guards against nested environment mutation invalidating previous `getenv` pointers.
