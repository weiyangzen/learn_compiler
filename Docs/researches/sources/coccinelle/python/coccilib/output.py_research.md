# Research: sources/coccinelle/python/coccilib/output.py

## Purpose
Defines the base Python output protocol for Coccinelle and a simple console implementation.

## Important APIs/Data Structures
The `Output` class provides overridable hooks `include_match`, `register_match`, `finalise`, and helper methods `combine`, `print_main`, `print_sec`, and `print_secs`. `Console` extends `Output` and implements `register_match`.

## Control Flow
`combine` deep-copies a meta-variable object and associated locations, then attaches convenience fields `location` and `locations`. `Console.register_match` first calls `include_match`, then prints one line per `(variable, message)` pair when inclusion is enabled.

## Dependencies
Imports `deepcopy` from `copy` and lazily imports `coccilib.org` inside helper methods.

## Integration Points
`yes_pycocci.ml` dynamically subclasses the configured output class and wires OCaml callbacks into it. Python semantic patch code can also inherit from `Output` to customize reporting.

## Risks
The base hooks are mostly stubs, so misuse is easy if a subclass forgets to override `register_match` or `include_match`. Deep-copying large match objects may also be expensive.

## Test/Build Signals
A useful signal is creating a trivial subclass and verifying `register_match` and `combine` behave as expected from embedded Python.
