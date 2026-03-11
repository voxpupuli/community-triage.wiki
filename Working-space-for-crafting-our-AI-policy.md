It is time for an AI policy. AI is coming for us whether we are ready or not, so we need to have standards for what we accept or decline. There is some existing conversation in [community-triage#93](https://github.com/voxpupuli/community-triage/issues/93) and this page can serve as a focal point for collaboratively creating a solid, fair, and realistic policy.

| 🔔 This page is intended to be freely edited to iteratively refine the policy, and your help and insights are requested. Please give credit where due. If you copy language from another project's policy then note it as such.  |
|---|

- [@nmburgan] All AI-generated code must be carefully reviewed and understood by the committer before opening a PR. Responsibility for taking the first pass at reviewing AI-generated code must not lie with the PR reviewer.
- [@nmburgan] You are responsible for all AI-generated code included in your commits.
- [@binford2k] as much as many of us dislike and don't want to use AI, we cannot prohibit it, or people will just lie by omission and contribute it anyway
- [@binford2k] All commits augmented with AI ***must*** have annotations describing AI usage. Some examples:
    - Co-authored-by: Claude <noreply@anthropic.com> (preferred)
    - Assisted-by: AGENT_NAME:MODEL_VERSION [TOOL1] [TOOL2]
    - Assisted-by: Grok AI
    - Generated-by: chatgpt-4o