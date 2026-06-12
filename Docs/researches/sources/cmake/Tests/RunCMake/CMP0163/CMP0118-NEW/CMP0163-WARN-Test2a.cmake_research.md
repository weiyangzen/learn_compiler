# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0118-NEW/CMP0163-WARN-Test2a.cmake

## Purpose
This wrapper is a filename passthrough adapter for `CMP0163-WARN-Test2a.cmake`. It pins CMP0118=`NEW` and then includes a parent-level file with the exact same filename, which keeps this directory focused on policy setup instead of duplicating the test body.

## Important APIs/Data Structures
The file is a tiny policy wrapper. The important CMake entry points are `cmake_policy`, `cmake_path(GET CMAKE_CURRENT_LIST_FILE FILENAME ...)`, `include`. The key data items are the derived test stem (`testcase`, `test_file`, or `CMP0163_TESTCASE`) and the policy state selected before the include happens.

## Control Flow
The script sets CMP0118, captures only the basename of the current list file, and includes `../${test_file}` to reuse a peer implementation.

## Dependencies
It depends on a parent file with the same basename and on CMake resolving `CMAKE_CURRENT_LIST_FILE` consistently during nested includes.

## Integration Points
Its direct integration points are the shared common test in the parent directory and the same-base expectation files in this subset (no paired artifacts were listed). The wrapper itself does not assert outcomes; it delegates all observable behavior to the included file and the harness that captures stderr/result output.

## Risks
This wrapper is tightly coupled to the parent directory layout. If the mirrored parent file disappears or is renamed, the include fails immediately.

## Test/Build Signals
This is configure-time control logic only. There are no build rules or data files emitted here; success is signaled indirectly by the sibling `-stderr.txt` and optional `-result.txt` artifacts that describe the expected harness output for this policy cell.
