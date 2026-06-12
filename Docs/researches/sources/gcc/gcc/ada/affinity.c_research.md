# Research: sources/gcc/gcc/ada/affinity.c

## Purpose

`affinity.c` provides VxWorks SMP-specific helper functions to bind a task to a single CPU or to a CPU mask. It is a narrow OS adaptation layer for GNAT task affinity support.

## Important APIs/data structures

- `int __gnat_set_affinity (TASK_ID tid, unsigned cpu);`
- `int __gnat_set_affinity_mask (TASK_ID tid, unsigned mask);`
- `cpuset_t cpuset`
- VxWorks macros/functions:
  - `CPUSET_ZERO`
  - `CPUSET_SET`
  - `taskCpuAffinitySet`

## Control flow

- `__gnat_set_affinity`:
  - zero a `cpuset_t`,
  - set one CPU bit,
  - hand the set to `taskCpuAffinitySet`.
- `__gnat_set_affinity_mask`:
  - zero a `cpuset_t`,
  - iterate over every bit in the `unsigned mask`,
  - set each corresponding CPU bit in the VxWorks CPU set,
  - call `taskCpuAffinitySet`.

There is no local validation of CPU indices or masks; the underlying OS call is trusted to accept or reject the request.

## Dependencies

- VxWorks headers `taskLib.h` and `cpuset.h`.
- VxWorks task identifier type `TASK_ID`.
- Runtime consumers that need CPU affinity operations on this target.

## Integration points

- Complements the CPU and affinity support surface declared elsewhere in GNAT's OS layer.
- Intended for VxWorks builds where tasking/runtime code wants a simple C entry point rather than embedding OS-specific affinity code in Ada.

## Risks

- The mask width is limited to `sizeof(unsigned) * 8`, so wider OS CPU sets are not representable through `__gnat_set_affinity_mask`.
- No bounds or validity checking occurs before `CPUSET_SET`, so invalid `cpu` or `mask` bits are delegated entirely to VxWorks behavior.
- The file is OS-specific and short, which often means it can be overlooked by test coverage until a target-specific regression occurs.

## Test/build signals

- Successful compilation requires VxWorks SMP headers and affinity APIs to exist.
- The return value is the direct signal from `taskCpuAffinitySet`, so runtime tests would likely assert OS return codes rather than internal state.
- No standalone assertions or diagnostics are embedded in the file.
