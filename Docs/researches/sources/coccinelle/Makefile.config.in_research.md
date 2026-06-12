# Research: sources/coccinelle/Makefile.config.in

## Purpose

This makefile fragment is the configure-time template for generated build configuration. Early active content includes `VERSION=@PACKAGE_VERSION@`.

## Important APIs/Data Structures

Key variables include `VERSION`, `MAKELIBS`, `LNKLIBS`, `OPTLNKLIBS`, `INCLIBS`, `FLAGSLIBS`, `OPTFLAGSLIBS`, `SYSINCLIBS`, `SHELL`, `PKG_CONFIG`, `INSTALL`, `TAR` ....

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
