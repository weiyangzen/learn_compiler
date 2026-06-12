# Research: sources/cmake/Tests/RunCMake/VSSolution/SolutionItems/CMakeLists.txt

## Purpose
This file is a golden text fixture for the `CMakeLists` case in `SolutionItems` and anchors output-sensitive regression checks.

## Important APIs/Data Structures
No callable APIs are defined; the artifact is line-oriented reference data. Key tokens present: VERSION, DIRECTORY, APPEND, PROPERTY, VS_SOLUTION_ITEMS, REGULAR_EXPRESSION.

## Control Flow
There is no executable control flow in the artifact itself; the harness compares this snapshot against actual command output, generated file content, or exit-state results.

## Dependencies
Sibling case artifacts: extraneous.txt Nearest harness: `sources/cmake/Tests/RunCMake/VSSolution/RunCMakeTest.cmake`

## Integration Points
It serves as oracle data for sibling `*-check.cmake` scripts or the RunCMake result matcher, tying the case to exact diagnostics or return codes.

## Risks
The main risk is expectation drift: diagnostic wording, path formatting, generator-specific noise, or exit statuses can change across toolchain updates and invalidate the snapshot.

## Test/Build Signals
Local companions: extraneous.txt File snapshot: cmake_minimum_required(VERSION 3.10) project(SolutionItemsSubproject) set_property(DIRECTORY APPEND PROPERTY VS_SOLUTION_ITEMS extraneous.txt) source_group("Extraneous" REGULAR_EXPRESSION "[^.]+\\.txt")
