# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0118-WARN/CMP0163-NEW-Test2a.cmake

## Purpose
This wrapper is a special dispatcher for `CMP0163-NEW-Test2a.cmake`. It enables CMP0118 `NEW`, records its own stem for traceability, and then routes unconditionally into `Test-with-CMP0163-NEW.cmake` to exercise a dedicated CMP0163-specific branch.

## Important APIs/Data Structures
The file is a tiny policy wrapper. The important CMake entry points are `cmake_policy`, `cmake_path(GET CMAKE_CURRENT_LIST_FILE STEM ...)`, `include`. The key data items are the derived test stem (`testcase`, `test_file`, or `CMP0163_TESTCASE`) and the policy state selected before the include happens.

## Control Flow
The script sets CMP0118, captures the wrapper stem into `CMP0163_TESTCASE`, and includes a fixed shared helper rather than deriving a sibling name.

## Dependencies
It depends on `../Test-with-CMP0163-NEW.cmake` understanding `CMP0163_TESTCASE` and using it to decide which assertions to execute.

## Integration Points
Its direct integration points are the shared common test in the parent directory and the same-base expectation files in this subset (no paired artifacts were listed). The wrapper itself does not assert outcomes; it delegates all observable behavior to the included file and the harness that captures stderr/result output.

## Risks
Unlike the stem-rewrite wrappers, this path hard-codes a specific helper. That is simpler, but it also means name drift between the wrapper stem and helper logic is harder to detect locally.

## Test/Build Signals
This is configure-time control logic only. There are no build rules or data files emitted here; success is signaled indirectly by the sibling `-stderr.txt` and optional `-result.txt` artifacts that describe the expected harness output for this policy cell.
