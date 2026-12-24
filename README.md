# s4-target
pr-riskinator spike S4: Actions gate with octo-sts

The gate runs on `pull_request_target`, which needs an Actions policy that allows the event for the `riskinator*.yml` callers.

Fake comment
The gate runs on `workflow_run`, after the unprivileged `riskinator-signal` workflow that each PR triggers.
