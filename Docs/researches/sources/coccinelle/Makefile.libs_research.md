# Research: sources/coccinelle/Makefile.libs

## Purpose

This makefile fragment declares static OCaml library linkage recipes and flags. Early active content includes `LOCAL_pyml     = $(PYMLDIR)/pyml.cma`.

## Important APIs/Data Structures

Key variables include `LOCAL_pyml`, `LOCALOPT_pyml`, `GLOBAL_pyml`, `GLOBALOPT_pyml`, `FLAGS_pyml`, `OPTFLAGS_pyml`, `LOCAL_pcre2`, `LOCALOPT_pcre2`, `GLOBAL_pcre2`, `GLOBALOPT_pcre2`, `FLAGS_pcre2`, `OPTFLAGS_pcre2` ....

## Control Flow

Execution is declarative: downstream make invocations consume the variables and implicit rules defined here.

## Dependencies

The file depends on GNU make semantics plus the external tools named in its recipes or variables.

## Integration Points

It acts as a configuration surface consumed by sibling makefiles, configure output, or release scripts in this subset.

## Risks

Make behavior is sensitive to environment overrides, relative paths, and tool availability; small variable changes can alter the effective build graph.

## Test/Build Signals

This fragment exposes no direct target, so validation comes from parent make invocations that consume it.
